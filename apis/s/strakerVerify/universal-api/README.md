# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-13-as-14_1776102066580.png" alt="Straker Verify logo" width="28" height="28"> Straker Verify: Universal API

Verify translations, check quality, and manage human review projects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/strakerVerify/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.straker.ai/ai-platform/verify-translate
- **Vendor API docs:** https://api-verify.straker.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Token Balance](actions/get-token-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strakerVerify/actions/get-token-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Token Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Balance](actions/get-token-balance.md) | read | Retrieves your token balance from Straker Verify. |

