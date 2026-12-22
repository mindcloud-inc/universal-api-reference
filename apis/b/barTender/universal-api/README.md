# <img src="https://images.mindcloud.co/apps/icons/bar-tender_1784239365989.png" alt="BarTender logo" width="28" height="28"> BarTender: Universal API

Run BarTender Cloud automation scripts and print workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/barTender/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bartendersoftware.com/product/cloud
- **Vendor API docs:** https://help.seagullscientific.com/BarTenderCloud/Help/en/Content/API/API_Doc_BTC_API_Documentation_LP.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/barTender/actions/get-current-user/run" \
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
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user profile from BarTender Cloud. |

