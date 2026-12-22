# <img src="https://images.mindcloud.co/apps/icons/lakerafavicon_1776113614668.jpeg" alt="Lakera AI Guardrails logo" width="28" height="28"> Lakera AI Guardrails: Universal API

Screen AI interactions for prompt injection, data leakage, and policy violations with Lakera Guard.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lakeraAIGuardrails/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lakera.ai/
- **Vendor API docs:** https://docs.lakera.ai/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Policy Health](actions/check-policy-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lakeraAIGuardrails/actions/check-policy-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

## Actions (3)

### Guard Detector Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Detailed Detector Results](actions/get-detailed-detector-results.md) | read |  |

### Guard Screening Result

| Action | Operation | Description |
| --- | --- | --- |
| [Screen Content for Threats](actions/screen-content-for-threats.md) | read |  |

### Policy Health Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check Policy Health](actions/check-policy-health.md) | read |  |

