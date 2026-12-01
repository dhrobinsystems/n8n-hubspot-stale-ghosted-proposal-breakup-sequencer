# Sample Outputs & Rollout Verification Examples

All IDs, deal names, owner IDs, and URLs below are sanitized synthetic examples for documentation and testing.

## 1. Dry-Run Digest Output (`DRY_RUN=true`, `ONLY_TEST_RECORDS=true`)

When running in dry-run mode on synthetic `zzz_TEST_` deals, no notes are created in HubSpot and no deal properties are updated:

```json
{
  "channel": "YOUR_SLACK_CHANNEL_NAME",
  "mode": "DRY_RUN",
  "total_staged": 2,
  "digest_text": "*DRY-RUN Preview: Stale Ghosted Deals Qualifying for Breakup Draft (2)*\n• *zzz_TEST_Northwind_Proposal_v2* (`9001000011`) — Silent *14 business days* | Amount: USD 48000 | Owner: `10000101` | <[https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/9001000011](https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/9001000011)|Open Deal>\n  _Subject:_ Closing the loop on zzz_TEST_Northwind_Proposal_v2 — next steps?\n• *zzz_TEST_Contoso_Contract_Redline* (`9001000012`) — Silent *17 business days* | Amount: USD 92000 | Owner: `10000102` | <[https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/9001000012](https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/9001000012)|Open Deal>\n  _Subject:_ Closing the loop on zzz_TEST_Contoso_Contract_Redline — next steps?",
  "items": [
    {
      "deal_id": "9001000011",
      "deal_name": "zzz_TEST_Northwind_Proposal_v2",
      "is_test_record": true,
      "deal_stage": "YOUR_PROPOSAL_SENT_STAGE_ID",
      "pipeline": "default",
      "amount": 48000,
      "currency": "USD",
      "owner_id": "10000101",
      "close_date": "2026-10-15",
      "hubspot_deal_url": "[https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/9001000011](https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/9001000011)",
      "latest_signal_at": "2026-09-04T16:20:00.000Z",
      "silent_business_days": 14,
      "effective_threshold_business_days": 12,
      "prior_draft_status": "NONE",
      "prior_draft_staged_at": null,
      "prior_signal_at": null,
      "has_new_signal_since_draft": false,
      "cooldown_elapsed_business_days": 999,
      "in_cooldown": false,
      "signal_lookup_error": null,
      "qualifies_for_breakup_draft": true,
      "dry_run": true,
      "slack_channel_name": "YOUR_SLACK_CHANNEL_NAME",
      "run_timestamp_iso": "2026-09-24T08:00:00.000Z",
      "breakup_subject": "Closing the loop on zzz_TEST_Northwind_Proposal_v2 — next steps?",
      "breakup_draft_body": "Hi there,\n\nI haven't seen movement or a reply on zzz_TEST_Northwind_Proposal_v2 over the past 14 business days while it's been in review.\n\nTo keep your pipeline tidy and avoid cluttering your inbox, I plan to close out our active file unless you'd like to pick this back up or share updated timing.\n\nWould you like me to keep this open for a quick check-in next week, or close the file for now?\n\nBest,\nAccount Executive",
      "note_body_html": "[STAGED BREAKUP DRAFT - REQUIRES AE APPROVAL]&lt;br&gt;Deal: zzz_TEST_Northwind_Proposal_v2 (9001000011)&lt;br&gt;Silent Business Days: 14&lt;br&gt;Subject: Closing the loop on zzz_TEST_Northwind_Proposal_v2 — next steps?&lt;br&gt;&lt;br&gt;Hi there,&lt;br&gt;&lt;br&gt;I haven't seen movement or a reply on zzz_TEST_Northwind_Proposal_v2 over the past 14 business days while it's been in review.&lt;br&gt;&lt;br&gt;To keep your pipeline tidy and avoid cluttering your inbox, I plan to close out our active file unless you'd like to pick this back up or share updated timing.&lt;br&gt;&lt;br&gt;Would you like me to keep this open for a quick check-in next week, or close the file for now?&lt;br&gt;&lt;br&gt;Best,&lt;br&gt;Account Executive",
      "mode": "DRY_RUN",
      "staged_note_id": "DRY_RUN_NO_WRITE",
      "audit_summary": "[DRY-RUN WOULD STAGE] zzz_TEST_Northwind_Proposal_v2 (9001000011) | Silent: 14 business days | Owner: 10000101"
    }
  ]
}