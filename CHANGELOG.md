# Changelog

All notable changes to `n8n-hubspot-stale-ghosted-proposal-breakup-sequencer` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-09-26

### Added
- Importable n8n workflow (`n8n-hubspot-stale-ghosted-proposal-breakup-sequencer.json`) with weekday morning schedule trigger (`0 8 * * 1-5`) and runtime configuration normalization.
- HubSpot CRM v3 deal search across configurable target stages (`Proposal Sent` / `Contract Review`), sorted stalest-first (`hs_lastmodifieddate` ascending) with retry and backoff handling.
- Prospect-only engagement evaluation across associated emails (`INCOMING_EMAIL`), non-cancelled meetings (`!NO_SHOW`, `!CANCELED`, `!RESCHEDULED`), connected calls (`CONNECTED_CALL_DISPOSITION_IDS`), and stage-entry baseline dates (`hs_date_entered_<stageId>`).
- Business-day silence calculation excluding weekends and configurable holiday dates (`HOLIDAY_ISO_DATES`), with stage grace buffer (`STAGE_GRACE_DAYS`) and future-activity clamping.
- Fail-closed token and lookup guards (`HUBSPOT_ACCESS_TOKEN` / `HUBSPOT_PRIVATE_APP_TOKEN`) plus pre-write verification of custom `breakup_*` deal properties in live mode.
- Idempotency and cooldown guard (`RE_TRIGGER_COOLDOWN_BUSINESS_DAYS`) that yields when newer engagement signals arrive after a prior breakup draft was staged.
- Strict `DRY_RUN` default (`true` unless `false`) and synthetic test record filtering (`TEST_PREFIX_FILTER` / `ONLY_TEST_RECORDS`).
- Live staging mode (`DRY_RUN=false`) that creates an HTML-formatted HubSpot note associated to the deal (`associationTypeId: 214`), updates breakup tracking deal properties, captures the created note ID, and builds an AE digest summary.
- Repository files (`DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).