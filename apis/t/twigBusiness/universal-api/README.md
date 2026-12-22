# <img src="https://images.mindcloud.co/apps/icons/twig-business_1775823244586.png" alt="Twig Business logo" width="28" height="28"> Twig Business: Universal API

Create Twig agents, connect data sources, and query knowledge bases

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/twigBusiness/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.twig.so
- **Vendor API docs:** https://help.twig.so/product/developer-api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Lambda Logs](actions/get-lambda-logs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twigBusiness/actions/get-lambda-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lambda Logs](actions/get-lambda-logs.md) | read |  |
| [Get Process Logs](actions/get-process-logs.md) | read |  |
| [List Data Sources](actions/list-data-sources.md) | read |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Search Data Sources](actions/search-data-sources.md) | read |  |

