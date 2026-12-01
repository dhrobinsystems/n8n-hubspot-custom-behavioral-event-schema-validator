# n8n-hubspot-custom-behavioral-event-schema-validator

Validates incoming custom behavioral event payloads against registered HubSpot Event Definitions—catching mismatched property data types, unknown event names, and timestamp drift before ingestion fails silently.

```text
+-----------------------+      +-----------------------------+      +-----------------------------------+
| Webhook Event Ingress | ---> | Normalize Payload & Config  | ---> | Check Structural Envelope         |
+-----------------------+      +-----------------------------+      +-----------------------------------+
                                                                               |
                                            +----------------------------------+----------------------------------+
                                            | (Structural error)                                              | (Valid envelope)
                                            v                                                                 v
                           +---------------------------------+                              +------------------------------------+
                           | Validate Schema & Timestamp     |                              | Fetch HubSpot Event Definition     |
                           | Drift (with sandbox fallback)   |                              +------------------------------------+
                           +---------------------------------+                                                |
                                            |                                                                 v
                                            |                                               +------------------------------------+
                                            |                                               | Parse HubSpot Schema Response      |
                                            |                                               +------------------------------------+
                                            |                                                                 |
                                            |                                                                 v
                                            |                                               +------------------------------------+
                                            |                                               | Check Retryable Rate/Server Error  |
                                            |                                               +------------------------------------+
                                            |                                                 | (Retryable)       | (Terminal)
                                            |                                                 v                   |
                                            |                                       +-------------------+       |
                                            |                                       | Backoff Wait      |       |
                                            |                                       +-------------------+       |
                                            |                                                 |                   |
                                            +-------------------------------------------------+-------------------+
                                                                              |
                                                                              v
                                                        +-------------------------------------------+
                                                        | Validate Schema & Timestamp Drift         |
                                                        +-------------------------------------------+
                                                                              |
                                                                              v
                                                        +-------------------------------------------+
                                                        | Route Valid vs Invalid Event              |
                                                        +-------------------------------------------+
                                                          | (Valid)                               | (Invalid)
                                                          v                                       v
                                        +-----------------------------------+     +-----------------------------------+
                                        | Check Live Forward Safety Gate    |     | Quarantine Invalid Event Payload  |
                                        +-----------------------------------+     +-----------------------------------+
                                          | (Live permitted)  | (Dry-run)                       |
                                          v                   v                                 |
                         +-------------------------+ +-------------------------+                  |
                         | Forward Event to HubSpot| | Build Dry-Run Validation|                  |
                         | Ingest                  | | Receipt                 |                  |
                         +-------------------------+ +-------------------------+                  |
                                          |                   |                                 |
                                          +-------------------+---------------------------------+
                                                                              |
                                                                              v
                                                        +-------------------------------------------+
                                                        | Format Audit & Webhook Response           |
                                                        +-------------------------------------------+
```

```mermaid
flowchart LR
  A["Webhook Event Ingress"] --> B["Normalize Payload & Config"]
  B --> C["Check Structural Envelope"]
  C --> D["Fetch HubSpot Event Definition"]
  C --> E["Load Sandbox Schema Registry"]
  D --> F["Parse HubSpot Schema Response"]
  F --> G["Check Retryable Rate/Server Error"]
  G -->|"Retryable"| H["Backoff Wait Before Retry"]
  H --> D
  G -->|"Done"| I["Validate Schema & Timestamp Drift"]
  E --> I
  I --> J["Route Valid vs Invalid Event"]
  J -->|"Valid"| K["Check Live Forward Safety Gate"]
  J -->|"Invalid"| L["Quarantine Invalid Event Payload"]
  K -->|"Permitted"| M["Forward Event to HubSpot Ingest"]
  K -->|"Blocked"| N["Build Dry-Run Validation Receipt"]
  M --> O["Format Audit & Webhook Response"]
  N --> O
  L --> O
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
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Behavioral event ingestion pipelines frequently break in quiet ways: a frontend release renames a custom event, a tracking client sends a numeric property as a string, or a device or upstream producer emits timestamps far ahead or behind current time. When invalid payloads flow directly into CRM event ingestion without pre-flight verification, teams lose behavioral attribution, break workflow triggers, or fail to notice dropped signals until reporting anomalies appear.

| Operational Concern | Common Failure Mode | Design Solution in This Workflow |
| --- | --- | --- |
| **Reliability** | Transient network faults or HTTP `429` / `5xx` responses during schema lookup fail the entire request immediately. | `Parse HubSpot Schema Response` identifies retryable status codes and `Retry-After` headers, routing transient errors through `Check Retryable Rate/Server Error` and `Backoff Wait Before Retry`. |
| **Idempotency** | Retried webhooks or duplicate event submissions lack a correlation identifier across execution logs and audit outputs. | `Normalize Payload & Config` assigns a per-request `traceId` (`evt_<timestamp>_<random>`) and captures `receivedAt` alongside normalized identifiers (`email`, `utk`, `objectId`). |
| **Safety Gates** | Accidental configuration mistakes or test runs forward unverified or synthetic events into a live HubSpot portal. | Safe defaults enforce `SANDBOX_MODE=true`, `DRY_RUN=true`, and `ALLOW_LIVE_FORWARD=false`. Live forwarding requires all three conditions to permit production ingestion. |
| **Observability** | Rejected or malformed payloads disappear into raw logs without structured diagnostic reasons. | `Format Audit & Webhook Response` returns a consistent audit payload with `ok`, `outcome`, `violationCount`, `violations`, `warnings`, and `timestampCheck`. |
| **Schema & Data Integrity** | Mismatched data types (`string` vs. `number` or `boolean`), missing required properties, or unregistered property names corrupt event properties. | `Validate Schema & Timestamp Drift` verifies event registration, required fields, property types, unknown property rules, and timestamp drift bounds prior to forwarding. |
| **Failure Modes** | Unknown event names, unparseable timestamps, or excessive clock drift drop events silently or attach misleading timestamps. | Invalid payloads are routed to `Quarantine Invalid Event Payload` with explicit violation codes (`UNKNOWN_EVENT_NAME`, `PROPERTY_TYPE_MISMATCH`, `TIMESTAMP_FUTURE_DRIFT`, `TIMESTAMP_PAST_DRIFT`). |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

The workflow in `workflow.json` is organized across six functional stages:

1. **Triggers (`Webhook Event Ingress`)**
   - Exposes `POST /webhook/hubspot-custom-event-validate` (`webhookId: hubspot-custom-event-validate-webhook`).
   - Configured with `responseMode: "lastNode"` so the caller receives the final formatted validation and audit output.

2. **Config & Normalization (`Normalize Payload & Config`, `Check Structural Envelope`)**
   - Unwraps `rawInput.body` when present, loads environment variables and optional payload-level overrides, and applies safe defaults (`SANDBOX_MODE=true`, `DRY_RUN=true`, `ALLOW_LIVE_FORWARD=false`).
   - Normalizes `eventName` (or `event_name`), `occurredAt` (or `occurred_at` / `timestamp`), `identifier` (`email`, `utk`, `objectId`), and `properties`.
   - Records `MISSING_EVENT_NAME` in `structuralErrors` if no non-empty event name is supplied.

3. **Data Fetching & Extraction (`Load Sandbox Schema Registry`, `Fetch HubSpot Event Definition`)**
   - Queries HubSpot's custom behavioral event definition endpoint (`GET /events/v3/event-definitions/{eventName}`) using the `hubSpotAppToken` credential (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`).
   - Provides `Load Sandbox Schema Registry` with built-in test event definitions (`zzz_TEST_feature_activated` and `subscription_plan_changed`) for deterministic dry-run and sandbox testing.

4. **Validation, Diffing & Drift Evaluation (`Parse HubSpot Schema Response`, `Validate Schema & Timestamp Drift`, `Route Valid vs Invalid Event`)**
   - Normalizes HubSpot schema property types into `string`, `boolean`, `number`, and `datetime`, and extracts `requiredProperties`.
   - Parses `occurredAt` / `timestamp` (ISO-8601 strings or Unix epoch seconds/milliseconds) and compares drift against `MAX_FUTURE_DRIFT_SECONDS` and `MAX_PAST_DRIFT_SECONDS`.
   - Evaluates `UNKNOWN_EVENT_NAME`, `MISSING_REQUIRED_PROPERTY`, `UNKNOWN_EVENT_PROPERTY` (governed by `FAIL_ON_UNKNOWN_PROPERTY`), and `PROPERTY_TYPE_MISMATCH`.

5. **Rate Limits, Retries & Backoff (`Check Retryable Rate/Server Error`, `Backoff Wait Before Retry`)**
   - Marks HTTP `429` and `500`–`599` responses as `retryable: true` and extracts `Retry-After` when present.
   - Routes retryable schema fetch responses through `Backoff Wait Before Retry` before retrying `Fetch HubSpot Event Definition`.

6. **Safety Gating, Quarantine & Reporting (`Check Live Forward Safety Gate`, `Forward Event to HubSpot Ingest`, `Build Dry-Run Validation Receipt`, `Quarantine Invalid Event Payload`, `Format Audit & Webhook Response`)**
   - `Check Live Forward Safety Gate` permits `Forward Event to HubSpot Ingest` (`POST https://api.hubapi.com/events/v3/send`) only when `sandboxMode` is `false`, `dryRun` is `false`, and `allowLiveForward` is `true`.
   - Valid events under safe/dry-run flags produce a `Build Dry-Run Validation Receipt` with `liveForwardExecuted: false` and `plannedHubSpotPayload`.
   - Invalid events route to `Quarantine Invalid Event Payload` with full violation details and `liveForwardExecuted: false`.

## Prerequisites & Required Scopes / Credentials

- **n8n Platform:** An n8n instance supporting the node versions in `workflow.json` (`webhook` v2, `code` v2, `if` v2, `httpRequest` v4.2, `wait` v1.1, `stickyNote` v1) with `executionOrder: "v1"`.
- **HubSpot Credential (`hubSpotAppToken`):** Configure a HubSpot Private App credential in n8n using placeholder name `YOUR_HUBSPOT_CREDENTIAL`, placeholder ID `YOUR_HUBSPOT_CREDENTIAL_ID`, and placeholder token `YOUR_HUBSPOT_TOKEN`.
- **Required HubSpot Scopes:**
  - Custom behavioral event definition read scope (such as `behavioral_events.event_definitions.read`) for `Fetch HubSpot Event Definition`.
  - Custom behavioral event send/ingestion scope (such as `behavioral_events.send`) for `Forward Event to HubSpot Ingest` once live forwarding is enabled.
- **Pre-Run Checklist:**
  - Keep `SANDBOX_MODE=true`, `DRY_RUN=true`, and `ALLOW_LIVE_FORWARD=false` during initial testing.
  - Connect credentials to a sandbox or non-production HubSpot portal before enabling live calls.
  - Verify no production secrets, real customer records, or live webhook endpoints are committed to version control.

## Quick Start & Staged Go-Live Steps

### Stage 1: Import and Keep Safe Defaults Active

1. Copy `.env.example` to `.env` and keep `SANDBOX_MODE=true`, `DRY_RUN=true`, and `ALLOW_LIVE_FORWARD=false`.
2. Import `workflow.json` into n8n (`Workflows` -> `Import from File`).
3. Bind your `hubSpotAppToken` credential (`YOUR_HUBSPOT_CREDENTIAL`) to **Fetch HubSpot Event Definition** and **Forward Event to HubSpot Ingest**.
4. Test manually or in an isolated test environment before activating for broader traffic.

### Stage 2: Run a Dry-Run Validation Check with a Valid Payload

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-custom-event-validate" \
  -H "Content-Type: application/json" \
  -d '{
    "eventName": "zzz_TEST_feature_activated",
    "occurredAt": "2026-12-01T14:30:00.000Z",
    "email": "qa.tester@example.invalid",
    "properties": {
      "feature_key": "schema_guard_v1",
      "seat_count": 15,
      "is_trial": true
    }
  }'
```

Expected response: `ok: true`, `outcome: "VALIDATED_DRY_RUN_ONLY"`, `liveForwardExecuted: false`, and `plannedHubSpotPayload` populated.

### Stage 3: Verify Quarantine on Type Mismatch and Unknown Property

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-custom-event-validate" \
  -H "Content-Type: application/json" \
  -d '{
    "eventName": "zzz_TEST_feature_activated",
    "occurredAt": "2026-12-01T14:30:00.000Z",
    "email": "qa.tester@example.invalid",
    "properties": {
      "feature_key": "schema_guard_v1",
      "seat_count": "fifteen",
      "unexpected_flag": 1
    }
  }'
```

Expected response: `ok: false`, `outcome: "QUARANTINED_SCHEMA_VIOLATION"`, `liveForwardExecuted: false`, and entries in `violations` for `UNKNOWN_EVENT_PROPERTY` and `PROPERTY_TYPE_MISMATCH`.

### Stage 4: Staged Live Rollout

1. Point `HUBSPOT_EVENTS_API_BASE_URL` and `HUBSPOT_INGEST_ENDPOINT` to a sandbox HubSpot portal first.
2. Validate payloads against live HubSpot event definitions while keeping `DRY_RUN=true` and `ALLOW_LIVE_FORWARD=false`.
3. Only after verifying validation accuracy and drift tolerances, set `SANDBOX_MODE=false`, `DRY_RUN=false`, and `ALLOW_LIVE_FORWARD=true` in a controlled environment.

## Configuration / Environment Variables & Parameters

### Environment Variables (`.env`)

| Variable | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `SANDBOX_MODE` | boolean string | `"true"` | When `"true"`, blocks live HubSpot ingestion forwarding and enforces safe sandbox mode. |
| `DRY_RUN` | boolean string | `"true"` | When `"true"`, performs full validation and generates `plannedHubSpotPayload` without sending live events to HubSpot. |
| `ALLOW_LIVE_FORWARD` | boolean string | `"false"` | Master gate for live forwarding to `HUBSPOT_INGEST_ENDPOINT`. Requires `SANDBOX_MODE="false"`, `DRY_RUN="false"`, and `ALLOW_LIVE_FORWARD="true"` to forward live events. |
| `HUBSPOT_EVENTS_API_BASE_URL` | string (URL) | `"https://api.hubapi.com"` | Base URL for event definition lookups (`/events/v3/event-definitions/{eventName}`). |
| `HUBSPOT_INGEST_ENDPOINT` | string (URL) | `"https://api.hubapi.com/events/v3/send"` | Target endpoint for forwarding validated events when live forwarding is permitted. |
| `MAX_FUTURE_DRIFT_SECONDS` | number (seconds) | `300` | Maximum allowed seconds a payload timestamp may be ahead of current time before triggering `TIMESTAMP_FUTURE_DRIFT`. |
| `MAX_PAST_DRIFT_SECONDS` | number (seconds) | `31536000` | Maximum allowed seconds a payload timestamp may be behind current time (365 days) before triggering `TIMESTAMP_PAST_DRIFT`. |
| `FAIL_ON_UNKNOWN_PROPERTY` | boolean string | `"true"` | When `"true"`, properties absent from the schema are added to `violations` (`UNKNOWN_EVENT_PROPERTY`); when `"false"`, they are recorded in `warnings`. |
| `MAX_RETRIES` | number | `3` | Retry budget configuration value for transient schema fetch errors. |
| `RETRY_BASE_DELAY_MS` | number (ms) | `1000` | Base retry backoff delay configuration value in milliseconds. |
| `SCHEMA_CACHE_TTL_SECONDS` | number (seconds) | `300` | Schema cache TTL configuration value in seconds. |
| `ALERT_WEBHOOK_URL` | string (URL) | `""` | Optional placeholder URL for external alert destinations. |

### Payload-Level Override Keys

Webhook payloads may optionally pass overrides in the request body:

- `sandbox_mode`, `dry_run`, `allow_live_forward`
- `max_future_drift_seconds`, `max_past_drift_seconds`, `fail_on_unknown_property`

## Data / Payload / Field / Assertion Reference

### Example Incoming Payload

```json
{
  "eventName": "subscription_plan_changed",
  "occurredAt": "2026-12-01T14:30:00.000Z",
  "email": "operator@example.invalid",
  "utk": "00000000000000000000000000000000",
  "objectId": "100000001",
  "properties": {
    "previous_plan": "starter",
    "new_plan": "growth",
    "mrr_delta": 250,
    "effective_immediately": true
  }
}
```

### Validation Rules & Violation Codes

| Check | Expected Condition | Violation / Warning Code |
| --- | --- | --- |
| **Event Name** | Non-empty string (`eventName` or `event_name`) | `MISSING_EVENT_NAME` |
| **Schema Lookup** | Event exists in HubSpot schema or built-in sandbox registry | `UNKNOWN_EVENT_NAME` |
| **Required Properties** | All properties in `schema.requiredProperties` are present and non-empty | `MISSING_REQUIRED_PROPERTY` |
| **Property Data Type** | Matches `string`, `number` (finite), `boolean`, or `datetime` (valid ISO string or epoch number) | `PROPERTY_TYPE_MISMATCH` |
| **Unknown Properties** | Property key exists in `schema.properties` or `FAIL_ON_UNKNOWN_PROPERTY=false` | `UNKNOWN_EVENT_PROPERTY` (violation or warning) |
| **Timestamp Parse** | Valid ISO-8601 string or epoch timestamp (or omitted with warning) | `INVALID_TIMESTAMP_FORMAT` (`MISSING_OCCURRED_AT` warning) |
| **Timestamp Drift** | Within `[-MAX_PAST_DRIFT_SECONDS, +MAX_FUTURE_DRIFT_SECONDS]` | `TIMESTAMP_FUTURE_DRIFT` / `TIMESTAMP_PAST_DRIFT` |

### Output Audit Shapes

- **Dry-Run Valid (`VALIDATED_DRY_RUN_ONLY`):** Includes `ok: true`, `liveForwardExecuted: false`, `safetyGateState`, `timestampCheck`, `warnings`, and `plannedHubSpotPayload`.
- **Quarantined Invalid (`QUARANTINED_SCHEMA_VIOLATION`):** Includes `ok: false`, `liveForwardExecuted: false`, `violationCount`, `violations`, `warnings`, `timestampCheck`, `identifierSummary`, and `propertyKeysReceived`.

## Error Handling, Rate Limits & Edge Cases

- **Rate Limits (`429`) & Server Errors (`5xx`):** `Parse HubSpot Schema Response` sets `retryable: true` and captures `Retry-After` if present, routing through `Check Retryable Rate/Server Error` and `Backoff Wait Before Retry` back to `Fetch HubSpot Event Definition`.
- **Missing Event Definitions (`404`):** Treated as non-retryable (`retryable: false`, `schemaFound: false`) and reported as `UNKNOWN_EVENT_NAME`.
- **Malformed or Partial Input:** Missing `eventName` is captured as a structural error; non-object `properties` normalize to `{}`; unparseable timestamps emit `INVALID_TIMESTAMP_FORMAT`.
- **Concurrency:** `executionOrder: "v1"` and unique `traceId` values prevent request cross-talk during parallel webhook executions.
- **Rollback & Recovery:** Default flags (`SANDBOX_MODE=true`, `DRY_RUN=true`, `ALLOW_LIVE_FORWARD=false`) prevent live HubSpot writes during testing. If live forwarding is enabled in error, set `ALLOW_LIVE_FORWARD=false` immediately and clean up any test events in your sandbox portal.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `UNKNOWN_EVENT_NAME` on every payload | Event name is unregistered in HubSpot or `SANDBOX_MODE` is active with a non-built-in event name. | Confirm the internal event name in HubSpot Event Definitions or test with `zzz_TEST_feature_activated` / `subscription_plan_changed` in sandbox mode. |
| `401` or `403` on schema lookup | `YOUR_HUBSPOT_CREDENTIAL` (`YOUR_HUBSPOT_TOKEN`) lacks required behavioral event read scopes or is invalid. | Update the credential in n8n with a valid token holding the required behavioral event read scope. |
| `PROPERTY_TYPE_MISMATCH` on numbers | Numeric property is serialized as a string (for example `"15"` instead of `15`). | Emit numeric values as unquoted JSON numbers from the event producer. |
| `TIMESTAMP_FUTURE_DRIFT` on recent events | Producer clock or timezone offset exceeds `MAX_FUTURE_DRIFT_SECONDS` (default `300`s). | Sync clocks with NTP, use UTC timestamps, or raise `MAX_FUTURE_DRIFT_SECONDS` for intentionally delayed events. |
| Valid events are not sent to HubSpot | Any of `SANDBOX_MODE=true`, `DRY_RUN=true`, or `ALLOW_LIVE_FORWARD=false` remains enabled. | Set `SANDBOX_MODE=false`, `DRY_RUN=false`, and `ALLOW_LIVE_FORWARD=true` after completing staging checks. |
| Unregistered extra fields reject events | `FAIL_ON_UNKNOWN_PROPERTY` is `"true"` and payloads contain extra keys. | Register the property in HubSpot Event Definitions or set `FAIL_ON_UNKNOWN_PROPERTY=false` to log warnings instead. |

## Repository Layout

```text
n8n-hubspot-custom-behavioral-event-schema-validator/
├── workflow.json              # Importable n8n workflow with validation, retry, gating, and quarantine nodes
├── README.md                  # Engineering documentation and operational runbook
├── DISCLAIMER.md              # Standalone liability limitation and automation risk disclaimer
├── LICENSE                    # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md               # Version log in Keep a Changelog format
├── .env.example               # Environment configuration template with safe placeholders
├── .gitignore                 # Ignore rules for secrets, credentials, test outputs, and OS/editor files
└── examples/
    └── sample-output.md       # Sanitized sample outputs for valid dry-run and quarantined responses
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-custom-behavioral-event-schema-validator`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
