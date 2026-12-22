# <img src="https://images.mindcloud.co/apps/icons/linguin-ai-icon-192_1775497848913.png" alt="Linguin AI logo" width="28" height="28"> Linguin AI: Universal API

Use Linguin AI to detect languages, detect profanity, inspect account usage status, and list supported languages through the official API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linguinAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://linguin.ai/
- **Vendor API docs:** https://linguin.ai/api-docs/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Status](actions/get-account-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linguinAI/actions/get-account-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Account Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Status](actions/get-account-status.md) | read |  |

### Bulk Language Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Detect Language](actions/bulk-detect-language.md) | create |  |

### Bulk Profanity Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Detect Profanity](actions/bulk-detect-profanity.md) | create |  |

### Language Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Language](actions/detect-language.md) | create |  |

### Profanity Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Profanity](actions/detect-profanity.md) | create |  |

### Supported Languages

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Languages](actions/list-supported-languages.md) | read |  |

