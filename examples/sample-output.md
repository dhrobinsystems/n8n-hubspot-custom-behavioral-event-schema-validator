# Sample Outputs (`n8n-hubspot-custom-behavioral-event-schema-validator`)

Below are sanitized sample responses produced by `Format Audit & Webhook Response` across a valid dry-run payload and a quarantined payload containing type mismatches, drift/field checks, and an unknown property.

## 1. Valid Payload in Dry-Run Mode (`VALIDATED_DRY_RUN_ONLY`)

Input summary:
- `eventName`: `"zzz_TEST_feature_activated"`
- `occurredAt`: `"2026-12-01T14:30:00.000Z"`
- `properties`: `{"feature_key": "schema_guard_v1", "seat_count": 15, "is_trial": true}`

Output JSON:

```json
{
  "ok": true,
  "traceId": "evt_1796135400000_x8k2p9",
  "timestamp": "2026-12-01T14:30:00.120Z",
  "outcome": "VALIDATED_DRY_RUN_ONLY",
  "liveForwardExecuted": false,
  "safetyGateState": {
    "sandboxMode": true,
    "dryRun": true,
    "allowLiveForward": false
  },
  "eventName": "zzz_TEST_feature_activated",
  "schemaSource": "SANDBOX_OR_DRY_RUN_REGISTRY",
  "timestampCheck": {
    "status": "WITHIN_TOLERANCE",
    "driftSeconds": 0,
    "parsedIso": "2026-12-01T14:30:00.000Z"
  },
  "warnings": [],
  "plannedHubSpotPayload": {
    "eventName": "zzz_TEST_feature_activated",
    "occurredAt": "2026-12-01T14:30:00.000Z",
    "properties": {
      "feature_key": "schema_guard_v1",
      "seat_count": 15,
      "is_trial": true
    },
    "identifier": {
      "email": "qa.tester@example.invalid",
      "utk": null,
      "objectId": null
    }
  }
}