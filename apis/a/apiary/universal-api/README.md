# <img src="https://images.mindcloud.co/apps/icons/apiary-logo-source_1775488457184.png" alt="Apiary logo" width="28" height="28"> Apiary: Universal API

Apiary is Oracle's API design and documentation platform. This app wraps the token-backed Apiary management routes and public documentation endpoints that are currently exposed and tenant-verifiable.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/apiary/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://apiary.io
- **Vendor API docs:** https://apiary.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List APIs](actions/list-ap-is.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apiary/actions/list-ap-is/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Blueprint Snapshot](actions/get-api-blueprint-snapshot.md) | read |  |
| [Get API Documentation Snapshot](actions/get-api-documentation-snapshot.md) | read |  |
| [Get API Summary](actions/get-api-summary.md) | read |  |
| [List APIs](actions/list-ap-is.md) | read | Finds APIs in your Apiary account. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Blueprint](actions/fetch-blueprint.md) | read | Retrieves an API blueprint from Apiary by API name. |
| [Publish Blueprint](actions/publish-blueprint.md) | update | Publishes an API blueprint in Apiary. |

