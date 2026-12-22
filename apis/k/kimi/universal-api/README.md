# <img src="https://images.mindcloud.co/apps/icons/kimi-color_1778178548999.png" alt="Kimi logo" width="28" height="28"> Kimi: Universal API

Use Kimi by Moonshot AI to generate chat completions, estimate tokens, inspect available models and balances, manage files, and run batch API jobs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kimi/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://platform.kimi.ai
- **Vendor API docs:** https://platform.kimi.ai/docs/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kimi/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Check Balance](actions/check-balance.md) | read | Retrieves your account balance from Kimi. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves your uploaded files from Kimi. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves the available models from Kimi. |

