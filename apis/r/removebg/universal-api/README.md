# <img src="https://images.mindcloud.co/apps/icons/removebg_1773862957761.png" alt="Remove.bg logo" width="28" height="28"> Remove.bg: Universal API

Remove backgrounds, check credits, and submit improvement samples

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/removebg/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.remove.bg
- **Vendor API docs:** https://www.remove.bg/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/removebg/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account credit balances from Remove.bg. |

### Background Removal Result

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Background](actions/remove-background.md) | create | Creates a background-removed image in Remove.bg. |

### Improvement Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Improvement](actions/submit-improvement.md) | create | Creates an improvement submission in Remove.bg. |

