# n8n-hubspot-stale-ghosted-proposal-breakup-sequencer

Watches HubSpot deals sitting in **Proposal Sent** or **Contract Review** with zero prospect email replies, non-cancelled meeting activity, or connected call signals for 10+ business days (plus configurable stage grace and stage-entry baseline protection), staging a permission-based **"closing the file"** breakup email draft for the AE without sending external emails automatically.

```text
+-------------------------------------------------------------------------+
| Schedule Trigger (Weekday 08:00) -> Normalize Runtime Config            |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| Search Candidate Deals (HubSpot CRM v3 Search, ASC hs_lastmodifieddate) |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| Evaluate Silence & Idempotency (Fail-Closed Token, Property & Signal)   |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| Filter Qualifying Stale Deals -> Live Mode Gate (DRY_RUN=false)         |
+-------------------------------------------------------------------------+
             |                                               |
        [LIVE: false]                                 [DRY_RUN: true]
             |                                               |
             v                                               v
+----------------------------------------+      +--------------------------+
| Stage Breakup Draft Note (HTML <br>)   |      | Format Dry-Run Audit     |
| -> Update Deal Breakup State           |      | Item                     |
| -> Format Live Audit Item              |      +--------------------------+
+----------------------------------------+                   |
             \                                               /
              +-----------------------+---------------------+
                                      |
                                      v
+-------------------------------------------------------------------------+
| Build AE Digest Summary (Ready for Slack / Downstream Review)           |
+-------------------------------------------------------------------------+
```

```mermaid
flowchart TD
  A["Schedule Trigger (Weekday 08:00)"] --> B["Normalize Runtime Config"]
  B --> C["Search Candidate Deals (HubSpot)"]
  C --> D["Evaluate Silence & Idempotency"]
  D --> E["Filter Qualifying Stale Deals"]
  E --> F{"Live Mode Gate (DRY_RUN=false)"}
  F -- "Live (DRY_RUN=false)" --> G["Stage Breakup Draft Note (HubSpot)"]
  G --> H["Update Deal Breakup State (HubSpot)"]
  H --> I["Format Live Audit Item"]
  F -- "Dry-Run (DRY_RUN=true)" --> J["Format Dry-Run Audit Item"]
  I --> K["Build AE Digest Summary"]
  J --> K
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Breakup emails sent automatically to late-stage deals can damage active negotiations when an AE is speaking with stakeholders, when a prospect has an upcoming meeting or recent inbound signal, when a deal only recently entered the stage, or when weekends and holidays distort elapsed day counts. This workflow stages a permission-based **"closing the file"** draft for the AE to review and approve while enforcing strict safety gates, business-day silence math, and idempotent cooldown rules.

| Concern | Failure Mode in Naive Automations | Design Choice in This Workflow |
| :--- | :--- | :--- |
| **Reliability** | Transient HTTP errors fail an entire batch or repeated runs keep pulling the same unsorted slice of deals. | Retries transient HubSpot API errors (`429` and `5xx`) with exponential backoff in code and `retryOnFail` on HTTP nodes, sorts candidate deals by `hs_lastmodifieddate` ascending (`ASCENDING`), and checks up to the latest 100 associated IDs per engagement type. |
| **Idempotency** | Repeated runs stage duplicate breakup drafts, or a failed deal `PATCH` after note creation causes the next run to stage another note. | Checks that `breakup_draft_staged_at`, `breakup_draft_status`, and `breakup_last_signal_at` exist in HubSpot before any live write, tracks staging timestamps and signal dates on the deal, and enforces `RE_TRIGGER_COOLDOWN_BUSINESS_DAYS` unless a newer signal arrives. |
| **Safety Gates** | Live mode turns on accidentally on empty/typo values, missing tokens or failed lookups make every deal look ghosted, or outbound emails fire automatically. | Defaults to `DRY_RUN=true` (live writes run only when `DRY_RUN` is strictly `false`), throws if `HUBSPOT_ACCESS_TOKEN` / `HUBSPOT_PRIVATE_APP_TOKEN` is missing when deals exist, fails closed per deal on lookup errors (`qualifiesForBreakupDraft` requires `!lookupError`), aborts the run if all lookups fail, supports `ONLY_TEST_RECORDS` / `TEST_PREFIX_FILTER`, and stages a note rather than sending external email. |
| **Observability** | Operators cannot tell whether zero staged items reflect a clean pipeline or a configuration/lookup issue. | Emits structured per-item audit summaries (`DRY_RUN` vs `LIVE`), captures `staged_note_id` from the note-creation node (`Stage Breakup Draft Note (HubSpot)`), and aggregates a consolidated `Build AE Digest Summary` payload. |
| **Schema & Data Integrity** | Outbound AE emails, cancelled/no-show meetings, unconnected calls, stage moves, or calendar days distort silence calculations. | Filters emails to `INCOMING_EMAIL`, excludes `NO_SHOW` / `CANCELED` / `RESCHEDULED` meetings, matches connected calls against `CONNECTED_CALL_DISPOSITION_IDS`, caps future-dated timestamps to `runNow`, anchors baseline silence against `hs_date_entered_<stageId>`, excludes weekends and `HOLIDAY_ISO_DATES`, applies `STAGE_GRACE_DAYS`, and formats note bodies with HTML escaping and `<br>` tags. |
| **Failure Modes** | Empty search batches or missing optional fields throw uncaught null/undefined errors. | Returns a non-mutating `empty_batch: true` item when zero deals match and coerces missing optional deal properties safely. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### End-to-End Execution Flow

```text
[1. Trigger & Config]
  Schedule Trigger (Weekday 08:00)
        |
        v
  Normalize Runtime Config  (strict DRY_RUN boolean, target stages, business-day & cooldown
        |                    thresholds, test filters, holiday dates, call disposition GUIDs)

[2. Candidate Discovery & Signal Evaluation]
  Search Candidate Deals (HubSpot)  (POST /crm/v3/objects/deals/search, ASC hs_lastmodifieddate,
        |                            requests deal + hs_date_entered_<stageId> properties)
        v
  Evaluate Silence & Idempotency    (verifies token & breakup_* properties in live mode,
        |                            inspects latest 100 emails/meetings/calls & deal signals,
        |                            computes silent_business_days, cooldown & fail-closed gate)
        v
  Filter Qualifying Stale Deals     (keeps items where qualifies_for_breakup_draft === true)

[3. Safety Gate, Mutation & Digest]
  Live Mode Gate (DRY_RUN=false)
    |-- true  --> Stage Breakup Draft Note (HubSpot)  (POST /crm/v3/objects/notes, HTML <br> body)
    |                 |
    |                 v
    |             Update Deal Breakup State (HubSpot) (PATCH /crm/v3/objects/deals/{id})
    |                 |
    |                 v
    |             Format Live Audit Item            (reads staged_note_id from note-creation node)
    |                 |
    |-- false --> Format Dry-Run Audit Item
                      |
                      +-----------------------+
                                              |
                                              v
                                   Build AE Digest Summary
```

### Stage-by-Stage Breakdown

| Stage | Node(s) in Workflow | Responsibility & Operational Behavior |
| :--- | :--- | :--- |
| **Triggers** | `Schedule Trigger (Weekday 08:00)` | Runs Monday through Friday at `08:00` (`0 8 * * 1-5`) on the n8n schedule, or runs manually during testing with `active: false` on import. |
| **Config / Normalization** | `Normalize Runtime Config` | Normalizes `DRY_RUN` (`String($env.DRY_RUN ?? 'true').trim().toLowerCase() !== 'false'`), `TARGET_STAGE_IDS`, `MIN_BUSINESS_DAYS_STALE`, `STAGE_GRACE_DAYS`, `RE_TRIGGER_COOLDOWN_BUSINESS_DAYS`, `MAX_DEALS_PER_RUN`, `TEST_PREFIX_FILTER`, `ONLY_TEST_RECORDS`, `SLACK_CHANNEL_NAME`, `HUBSPOT_PORTAL_BASE_URL`, `HOLIDAY_ISO_DATES`, `CONNECTED_CALL_DISPOSITION_IDS`, and `run_timestamp_iso`. |
| **Data Fetching / Extraction** | `Search Candidate Deals (HubSpot)` & `Evaluate Silence & Idempotency` | Searches HubSpot deals in `target_stage_ids` sorted by `hs_lastmodifieddate` ascending, includes `hs_date_entered_<stageId>` properties for each configured stage, optionally filters by `TEST_PREFIX_FILTER` when `ONLY_TEST_RECORDS=true`, and queries v4 associations plus batch reads (up to the latest 100 IDs per type) for `emails`, `meetings`, and `calls`. |
| **Validation / Diffing / Polling / Matching** | `Evaluate Silence & Idempotency` & `Filter Qualifying Stale Deals` | Requires `HUBSPOT_ACCESS_TOKEN` or `HUBSPOT_PRIVATE_APP_TOKEN` when deals are returned; checks `breakup_draft_staged_at`, `breakup_draft_status`, and `breakup_last_signal_at` existence before live writes; accepts only `INCOMING_EMAIL`, non-cancelled/non-no-show/non-rescheduled meetings, and calls matching `CONNECTED_CALL_DISPOSITION_IDS`; caps future timestamps to `runNow`; anchors silence against `max(latestSignalDate, enteredStageDate)`; computes elapsed business days excluding weekends and `HOLIDAY_ISO_DATES`; applies `STAGE_GRACE_DAYS`; and evaluates `RE_TRIGGER_COOLDOWN_BUSINESS_DAYS` vs new signals since staging. |
| **Rate Limits / Retries / Backoff** | `Search Candidate Deals (HubSpot)`, `Evaluate Silence & Idempotency`, `Stage Breakup Draft Note (HubSpot)`, `Update Deal Breakup State (HubSpot)` | Configures `retryOnFail: true` (`maxTries` `3`–`4`, `waitBetweenTries: 1500` ms) and `timeout: 15000` ms on HTTP nodes, plus a `hs()` helper in the Code node that retries on missing status, `429`, or `5xx` with exponential backoff (`500 * 2^(attempt-1)` ms, up to 3 attempts, `10000` ms timeout). |
| **Cleanup / State / Reporting** | `Live Mode Gate (DRY_RUN=false)`, `Stage Breakup Draft Note (HubSpot)`, `Update Deal Breakup State (HubSpot)`, `Format Live Audit Item`, `Format Dry-Run Audit Item`, `Build AE Digest Summary` | Gates CRM writes behind `DRY_RUN=false`. In live mode, creates an HTML-escaped (`<br>`) HubSpot note associated to the deal (`associationTypeId: 214`), updates `breakup_draft_staged_at`, `breakup_draft_status` (`STAGED_PENDING_AE_APPROVAL`), and `breakup_last_signal_at`, and reads the note ID from `Stage Breakup Draft Note (HubSpot)`. Both branches converge in `Build AE Digest Summary`. |

## Prerequisites & Required Scopes / Credentials

### Platform & Version Requirements

- **n8n:** n8n instance supporting Schedule Trigger `v1.2`, Set `v3.4`, HTTP Request `v4.2`, Code `v2`, Filter `v2`, and If `v2` (`executionOrder: "v1"`).
- **HubSpot Portal:** A HubSpot CRM portal with deals in **Proposal Sent** and **Contract Review** stages and custom deal properties for tracking breakup draft state.

### Credentials & Required Scopes

This workflow uses **both** a HubSpot OAuth2 credential (for the HTTP Request nodes) and a HubSpot token environment variable (`HUBSPOT_ACCESS_TOKEN` or `HUBSPOT_PRIVATE_APP_TOKEN`, for the Code node's engagement lookups and property checks):

- **n8n HubSpot OAuth2 Credential (`YOUR_HUBSPOT_CREDENTIAL`):** Bound to `Search Candidate Deals (HubSpot)`, `Stage Breakup Draft Note (HubSpot)`, and `Update Deal Breakup State (HubSpot)`.
- **Environment Token (`HUBSPOT_ACCESS_TOKEN` or `HUBSPOT_PRIVATE_APP_TOKEN`):** Required by `Evaluate Silence & Idempotency` when candidate deals exist so engagement lookups do not silently treat active deals as ghosted.
- **Required HubSpot Scopes:**
  - `crm.objects.deals.read` and `crm.objects.deals.write` (including reading deal property definitions for `breakup_*` and patching deal breakup state).
  - Engagement read scopes (`crm.objects.emails.read`, `crm.objects.meetings.read`, `crm.objects.calls.read` / `sales-email-read`) for reading associated engagement timestamps and directions/outcomes/dispositions.
  - `crm.objects.notes.write` for staging breakup draft notes in live mode.

### Pre-Run Checklist

1. Create the three custom deal properties in HubSpot: `breakup_draft_staged_at` (Date/DateTime), `breakup_draft_status` (Single-line text), and `breakup_last_signal_at` (Date/DateTime).
2. Replace `YOUR_PROPOSAL_SENT_STAGE_ID` and `YOUR_CONTRACT_REVIEW_STAGE_ID` (or set `TARGET_STAGE_IDS`) with exact internal HubSpot stage IDs so `hs_date_entered_<stageId>` resolves properly.
3. Verify your portal's call disposition GUIDs for connected calls (`CONNECTED_CALL_DISPOSITION_IDS`, e.g., via HubSpot calling disposition settings or `GET /calling/v1/dispositions`).
4. Set `HUBSPOT_ACCESS_TOKEN` (or `HUBSPOT_PRIVATE_APP_TOKEN`) in the n8n environment, bind `YOUR_HUBSPOT_CREDENTIAL` on the HTTP Request nodes, and keep `DRY_RUN=true` and `ONLY_TEST_RECORDS=true` for initial testing.

## Quick Start & Staged Go-Live Steps

### Step 1: Import, Set Environment Variables & Bind Credentials

1. Copy `.env.example` to `.env` in your n8n runtime environment and set placeholders and `HUBSPOT_ACCESS_TOKEN`.
2. Import the workflow JSON into n8n (`active: false` by default).
3. Select your HubSpot OAuth2 credential (`YOUR_HUBSPOT_CREDENTIAL`) on `Search Candidate Deals (HubSpot)`, `Stage Breakup Draft Note (HubSpot)`, and `Update Deal Breakup State (HubSpot)`.

### Step 2: Dry-Run on Synthetic `zzz_TEST_` Deals

Keep `DRY_RUN=true`, `ONLY_TEST_RECORDS=true`, and `TEST_PREFIX_FILTER=zzz_TEST_`. Create a test deal named `zzz_TEST_Proposal_Ghost_Check` in a target stage with stale activity, then run the workflow manually and inspect `Build AE Digest Summary`:

```json
{
  "channel": "YOUR_SLACK_CHANNEL_NAME",
  "mode": "DRY_RUN",
  "total_staged": 1,
  "digest_text": "*DRY-RUN Preview: Stale Ghosted Deals Qualifying for Breakup Draft (1)*\n• *zzz_TEST_Proposal_Ghost_Check* (`9000000001`) — Silent *14 business days* | Amount: USD 25000 | Owner: `10000001` | <https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/9000000001|Open Deal>\n  _Subject:_ Closing the loop on zzz_TEST_Proposal_Ghost_Check — next steps?",
  "items": [
    {
      "deal_id": "9000000001",
      "deal_name": "zzz_TEST_Proposal_Ghost_Check",
      "is_test_record": true,
      "silent_business_days": 14,
      "signal_lookup_error": null,
      "qualifies_for_breakup_draft": true,
      "dry_run": true,
      "mode": "DRY_RUN",
      "staged_note_id": "DRY_RUN_NO_WRITE"
    }
  ]
}
```

### Step 3: Controlled Live Staging on Test Records

Set `DRY_RUN=false` while keeping `ONLY_TEST_RECORDS=true` and `MAX_DEALS_PER_RUN=5`. Run manually once and verify:

- `Evaluate Silence & Idempotency` passes the property existence check for `breakup_draft_staged_at`, `breakup_draft_status`, and `breakup_last_signal_at`.
- A note with HTML `<br>` line breaks (`note_body_html`) is created on the test deal and `staged_note_id` contains the created note's ID.
- The deal's `breakup_draft_status` becomes `STAGED_PENDING_AE_APPROVAL`, `breakup_draft_staged_at` is set, and a repeat run within `RE_TRIGGER_COOLDOWN_BUSINESS_DAYS` does not stage a duplicate.

### Step 4: Full Production Rollout

1. Set `ONLY_TEST_RECORDS=false` and configure `MIN_BUSINESS_DAYS_STALE`, `STAGE_GRACE_DAYS`, `RE_TRIGGER_COOLDOWN_BUSINESS_DAYS`, `CONNECTED_CALL_DISPOSITION_IDS`, and `HOLIDAY_ISO_DATES`.
2. Connect a downstream notification node (such as Slack) to `Build AE Digest Summary` if desired.
3. Activate the workflow in n8n to run on the weekday `08:00` schedule.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `DRY_RUN` | `boolean` | `true` | Evaluated as `String($env.DRY_RUN ?? 'true').trim().toLowerCase() !== 'false'`. Live CRM writes happen only when `DRY_RUN` is strictly `false`. |
| `HUBSPOT_ACCESS_TOKEN` / `HUBSPOT_PRIVATE_APP_TOKEN` | `string` | `""` | Bearer token used by `Evaluate Silence & Idempotency` for engagement lookups and live-mode property checks. Throws if missing when candidate deals are returned. |
| `TARGET_STAGE_IDS` | `string` (CSV) | `YOUR_PROPOSAL_SENT_STAGE_ID,YOUR_CONTRACT_REVIEW_STAGE_ID` | HubSpot internal deal stage IDs queried in `dealstage` `IN` filter and used to request `hs_date_entered_<stageId>`. |
| `MIN_BUSINESS_DAYS_STALE` | `number` | `10` | Minimum silent business days required before a deal is considered stale. |
| `STAGE_GRACE_DAYS` | `number` | `2` | Extra business days added to `MIN_BUSINESS_DAYS_STALE` (`effective_threshold_business_days = MIN_BUSINESS_DAYS_STALE + STAGE_GRACE_DAYS`, default `12`). |
| `RE_TRIGGER_COOLDOWN_BUSINESS_DAYS` | `number` | `15` | Business-day cooldown after `breakup_draft_staged_at` before re-staging unless a newer prospect signal arrives (`latestSignalDate > priorDraftStagedAt`). |
| `MAX_DEALS_PER_RUN` | `number` | `50` | Maximum deals requested in the HubSpot search payload (clamped to `1..100`), sorted by `hs_lastmodifieddate` ascending. |
| `TEST_PREFIX_FILTER` | `string` | `zzz_TEST_` | Deal name prefix used to set `is_test_record`. |
| `ONLY_TEST_RECORDS` | `boolean` | `false` | When `true`, skips deals whose `dealname` does not start with `TEST_PREFIX_FILTER`. |
| `CONNECTED_CALL_DISPOSITION_IDS` | `string` (CSV) | `f240bbac-87c9-4f6e-bf70-924b57d47db7` | Comma-separated call disposition GUIDs (case-insensitive) treated as connected calls. |
| `SLACK_CHANNEL_NAME` | `string` | `YOUR_SLACK_CHANNEL_NAME` | Channel label placed on `Build AE Digest Summary` output. |
| `HUBSPOT_PORTAL_BASE_URL` | `string` | `https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3` | Base URL used to build `hubspot_deal_url` (`<base>/<deal_id>`). |
| `HOLIDAY_ISO_DATES` | `string` (CSV) | `""` | Comma-separated `YYYY-MM-DD` dates excluded from business days in addition to Saturdays and Sundays. |

## Data / Payload / Field / Assertion Reference

### HubSpot Deal Search Request Payload

`Search Candidate Deals (HubSpot)` sends `POST https://api.hubapi.com/crm/v3/objects/deals/search` sorted by `hs_lastmodifieddate` ascending and includes `hs_date_entered_<stageId>` for each stage ID in `target_stage_ids`:

```json
{
  "filterGroups": [
    {
      "filters": [
        {
          "propertyName": "dealstage",
          "operator": "IN",
          "values": [
            "YOUR_PROPOSAL_SENT_STAGE_ID",
            "YOUR_CONTRACT_REVIEW_STAGE_ID"
          ]
        }
      ]
    }
  ],
  "sorts": [
    {
      "propertyName": "hs_lastmodifieddate",
      "direction": "ASCENDING"
    }
  ],
  "properties": [
    "dealname",
    "amount",
    "currency",
    "dealstage",
    "pipeline",
    "closedate",
    "hubspot_owner_id",
    "hs_lastmodifieddate",
    "hs_sales_email_last_replied",
    "hs_latest_meeting_activity",
    "breakup_draft_staged_at",
    "breakup_draft_status",
    "breakup_last_signal_at",
    "hs_date_entered_YOUR_PROPOSAL_SENT_STAGE_ID",
    "hs_date_entered_YOUR_CONTRACT_REVIEW_STAGE_ID"
  ],
  "limit": 50
}
```

### Evaluated Deal & Breakup Draft Schema

Emitted per deal by `Evaluate Silence & Idempotency`:

| Field | Type | Description |
| :--- | :--- | :--- |
| `deal_id` | `string` | HubSpot deal ID. |
| `deal_name` | `string` | Deal title (`properties.dealname` or `'Untitled Deal'`). |
| `is_test_record` | `boolean` | `true` if `deal_name` starts with `TEST_PREFIX_FILTER`. |
| `deal_stage` | `string` | Current `dealstage` value. |
| `amount` | `number` | Numeric `amount` (`0` if empty). |
| `currency` | `string` | Deal currency (`'USD'` default). |
| `owner_id` | `string` | Deal owner ID or `'UNASSIGNED'`. |
| `hubspot_deal_url` | `string` | Deal URL built from `HUBSPOT_PORTAL_BASE_URL` and `deal_id`. |
| `latest_signal_at` | `string \| null` | ISO timestamp of newest accepted signal (inbound email, non-cancelled meeting, connected call, or capped deal reply/meeting timestamp). |
| `silent_business_days` | `number` | Business days elapsed between `baselineDate` (`max(latestSignalDate, enteredStageDate)` fallback `hs_lastmodifieddate`) and `runNow`. |
| `effective_threshold_business_days` | `number` | `MIN_BUSINESS_DAYS_STALE + STAGE_GRACE_DAYS`. |
| `prior_draft_status` | `string` | Existing `breakup_draft_status` or `'NONE'`. |
| `has_new_signal_since_draft` | `boolean` | `true` when `priorDraftStagedAt` and `latestSignalDate` both exist and `latestSignalDate > priorDraftStagedAt`. |
| `in_cooldown` | `boolean` | `true` when prior draft exists, `!hasNewSignalSinceDraft`, and `cooldownElapsedDays < RE_TRIGGER_COOLDOWN_BUSINESS_DAYS`. |
| `signal_lookup_error` | `string \| null` | Truncated error message if engagement lookups failed for this deal, else `null`. |
| `qualifies_for_breakup_draft` | `boolean` | `Boolean(dealId && isStaleAndGhosted && !inCooldown && !lookupError)`. |
| `breakup_subject` | `string` | Subject line staged for AE review (`Closing the loop on <deal_name> — next steps?`). |
| `breakup_draft_body` | `string` | Plain-text permission-based breakup draft body. |
| `note_body_html` | `string` | HTML-escaped note text with newlines converted to `<br>` for HubSpot notes. |

### Key Assertions & Invariants

- **Human-in-the-Loop Only:** No email-sending endpoint is called; breakup drafts are staged as notes (`associationTypeId: 214`) and surfaced in `Build AE Digest Summary` for AE approval.
- **Fail-Closed Lookups & Writes:** Missing token when deals are found throws an error; per-deal lookup errors set `signal_lookup_error` and prevent staging (`!lookupError`); if every deal's lookup fails, the node throws; in live mode, missing `breakup_*` deal properties throw before creating notes or patching deals.
- **Accurate `staged_note_id`:** `Format Live Audit Item` reads `id` from `Stage Breakup Draft Note (HubSpot)`, not the deal `PATCH` response.

## Error Handling, Rate Limits & Edge Cases

- **HTTP 429 & Transient 5xx Errors:** HTTP Request nodes use `retryOnFail: true` (`maxTries` `3`–`4`, `waitBetweenTries: 1500` ms), and the Code node's `hs()` wrapper retries up to 3 times with `500 * 2^(attempt-1)` ms backoff when status is missing, `429`, or `>= 500`.
- **Engagement Volume Cap & Future Dates:** `latestEngagement` inspects up to the latest 100 associated IDs (`ids.slice(-100)`) per engagement type (`emails`, `meetings`, `calls`) and caps future-dated timestamps via `capToNow(d)` so upcoming meetings count as `runNow`.
- **Newly Entered Stage Protection:** `enteredStageDate` (`hs_date_entered_<props.dealstage>`) is combined with `latestSignalDate` in `baselineDate` so a deal that just entered **Proposal Sent** or **Contract Review** is not immediately flagged from older silence.
- **Empty & Malformed Inputs:** Zero search results emit a single `{ empty_batch: true, qualifies_for_breakup_draft: false, ... }` item; missing or invalid timestamps safely return `null`.
- **Dry-Run Cap Behavior:** Because dry-run performs no writes, deals are not updated in HubSpot, so the top `MAX_DEALS_PER_RUN` stalest deals can reappear across dry-run executions until live mode stages them.
- **Rollback & Cleanup:** Remove any `[STAGED BREAKUP DRAFT - REQUIRES AE APPROVAL]` notes created during testing and clear `breakup_draft_staged_at`, `breakup_draft_status`, and `breakup_last_signal_at` on test deals as needed.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Code node throws about `HUBSPOT_ACCESS_TOKEN` or `HUBSPOT_PRIVATE_APP_TOKEN`. | Candidate deals were found, but neither token environment variable is set in n8n. | Set `HUBSPOT_ACCESS_TOKEN` (or `HUBSPOT_PRIVATE_APP_TOKEN`) in the n8n environment and re-run. |
| Live mode throws that a `breakup_*` custom deal property is missing. | One or more of `breakup_draft_staged_at`, `breakup_draft_status`, or `breakup_last_signal_at` has not been created on HubSpot deals. | Create all three custom deal properties in HubSpot before running with `DRY_RUN=false`. |
| A deal with an outbound AE email, cancelled/no-show meeting, or unconnected call is still marked stale. | The workflow intentionally ignores outbound emails (`hs_email_direction !== 'INCOMING_EMAIL'`), `NO_SHOW`/`CANCELED`/`RESCHEDULED` meetings, and calls not matching `CONNECTED_CALL_DISPOSITION_IDS`. | Confirm whether a real prospect-side signal occurred, or verify your portal's connected call disposition GUID in `CONNECTED_CALL_DISPOSITION_IDS`. |
| `staged_note_id` or `Build AE Digest Summary` shows `DRY_RUN` when you expected live writes. | `DRY_RUN` is unset, empty, or not exact `'false'` (case-insensitive `'false'`). | Set `DRY_RUN=false` in your environment configuration and re-run. |
| `Search Candidate Deals (HubSpot)` returns no deals or `hs_date_entered_*` is empty. | `TARGET_STAGE_IDS` uses stage labels or placeholder IDs rather than internal HubSpot stage IDs. | Update `TARGET_STAGE_IDS` with exact internal deal stage IDs from HubSpot pipeline settings. |

## Repository Layout

```text
n8n-hubspot-stale-ghosted-proposal-breakup-sequencer/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── examples/
│   └── sample-output.md
└── n8n-hubspot-stale-ghosted-proposal-breakup-sequencer.json
```

| Path | Purpose |
| :--- | :--- |
| `n8n-hubspot-stale-ghosted-proposal-breakup-sequencer.json` | Importable n8n workflow with schedule trigger, config normalizer, HubSpot deal search, fail-closed engagement & silence evaluator, dry-run/live gate, note & deal state updaters, audit formatters, AE digest builder, and sticky notes. |
| `README.md` | Complete engineering documentation, diagrams, configuration reference, safety gates, and troubleshooting guide. |
| `DISCLAIMER.md` | Standalone liability limitation, CRM automation risk notice, and user compliance responsibilities. |
| `LICENSE` | MIT License copyrighted to `2026 dhRobin Systems`. |
| `CHANGELOG.md` | Release changelog in Keep a Changelog format starting at `v1.0.0`. |
| `.env.example` | Sanitized environment template with safe defaults and placeholders. |
| `.gitignore` | Ignores `.env`, `.env.*` (`!.env.example`), credentials, test outputs, and OS/editor files. |
| `examples/sample-output.md` | Sanitized dry-run and live staging sample outputs and rollout checklist. |

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-stale-ghosted-proposal-breakup-sequencer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
