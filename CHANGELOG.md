# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- Initial production-ready n8n workflow (`workflow.json`) for validating custom behavioral event payloads against HubSpot Event Definitions.
- Payload normalization, configuration loading, and structural envelope verification with safe defaults (`SANDBOX_MODE=true`, `DRY_RUN=true`, `ALLOW_LIVE_FORWARD=false`).
- HubSpot event definition lookup (`GET /events/v3/event-definitions/{eventName}`) with retry classification and backoff wait support for transient `429` and `5xx` responses, plus a built-in sandbox schema registry (`zzz_TEST_feature_activated`, `subscription_plan_changed`).
- Schema and drift validation checking event existence, required properties, property data types (`string`, `number`, `boolean`, `datetime`), unknown properties (`FAIL_ON_UNKNOWN_PROPERTY`), and timestamp drift (`MAX_FUTURE_DRIFT_SECONDS`, `MAX_PAST_DRIFT_SECONDS`).
- Three-way safety gate before HubSpot ingestion (`POST /events/v3/send`), dry-run receipt generation, and structured quarantine reporting for invalid payloads.
- Full engineering `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.