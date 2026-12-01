# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-stale-ghosted-proposal-breakup-sequencer`  
**Copyright:** © 2026 dhRobin Systems

## General Notice

Use at your own risk. The code, workflows, scripts, schemas, and documentation provided in this repository (`n8n-hubspot-stale-ghosted-proposal-breakup-sequencer`) are provided for educational, reference, and architectural demonstration purposes only.

## No Liability

To the fullest extent permitted by applicable law, the author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages of any kind—including, without limitation, loss of revenue, loss of deals or pipeline, corrupted or overwritten CRM records, accidental communication or drafting errors, service interruptions, rate-limit lockouts, or data loss—resulting from the use, misuse, modification, or deployment of these scripts, configurations, and workflows.

## CRM Data, Lead Routing & Alerting Risks

CRM and sales-ops automation carries inherent operational risks. Misconfigured stage filters, missing or mismatched custom property mappings, stale or unvalidated credentials, malformed API calls, clock/timezone drift, holiday calendar omissions, or overly frequent/aggressive polling can produce wrong silence or SLA calculations, misclassify active deals as ghosted, stage inappropriate drafts, overwrite CRM properties, exhaust API rate limits, flood Slack channels or rep digests, or cause deals and follow-ups to be missed or mis-routed.

Even when a workflow is designed to stage internal drafts rather than send external emails directly, downstream integrations, manual copy-paste actions by users, or modified nodes can introduce risk. Always verify read and write/mutation behavior and test thoroughly in a non-production environment before running against live CRM records.

## User Responsibility & Compliance

You are solely responsible for:

- **Legal, Privacy & Regulatory Compliance:** Complying with all applicable laws, regulations, and contractual obligations, including data-protection and privacy rules (such as GDPR, CCPA/CPRA, and CASL) and any employment or workplace-monitoring rules that may apply when tracking sales rep activity, deal aging, or performance digests.
- **Platform Terms & Rate Limits:** Respecting the rate limits, usage quotas, and terms of service of HubSpot, Slack, n8n, and any other third-party platform or service you connect.
- **Testing & Verification:** Properly testing and validating all configurations, custom properties, stage IDs, business-day rules, and permissions in a safe/staging environment—using synthetic test records (such as `zzz_TEST_`) and `DRY_RUN=true`—before connecting any workflow to production environments, live CRM data, or live notification channels.

## Relationship to License

This repository is licensed under the MIT License (see [LICENSE](LICENSE)) and is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement.