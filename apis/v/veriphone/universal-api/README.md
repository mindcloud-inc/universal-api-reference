# <img src="https://images.mindcloud.co/apps/icons/veriphone_1774540734127.png" alt="Veriphone logo" width="28" height="28"> Veriphone: Universal API

Validate phone numbers and look up carriers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/veriphone/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://veriphone.io
- **Vendor API docs:** https://veriphone.io/docs/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Example Phone Number](actions/get-example-phone-number.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veriphone/actions/get-example-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Example Phone Number](actions/get-example-phone-number.md) | read |  |
| [Validate Phone Number](actions/validate-phone-number.md) | read |  |

