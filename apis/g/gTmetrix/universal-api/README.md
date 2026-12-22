# <img src="https://images.mindcloud.co/apps/icons/g-tmetrix_1776279212606.png" alt="GTmetrix logo" width="28" height="28"> GTmetrix: Universal API

GTmetrix is a website performance testing platform for running page-speed tests, reading reports, managing tested pages, and retrieving performance artifacts through the GTmetrix REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gTmetrix/latest
- **Category:** IT Operations / Observability
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gtmetrix.com/
- **Vendor API docs:** https://gtmetrix.com/api/docs/2.0/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Status](actions/get-account-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gTmetrix/actions/get-account-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Status](actions/get-account-status.md) | read | Retrieves your current GTmetrix account status. |

