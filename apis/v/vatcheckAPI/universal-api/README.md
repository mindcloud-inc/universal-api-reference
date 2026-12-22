# <img src="https://images.mindcloud.co/apps/icons/vatcheckapi_1778086074994.png" alt="VatcheckAPI logo" width="28" height="28"> VatcheckAPI: Universal API

VAT number validation and lookup API for checking VAT number format, checksum, registration details, and account quota status.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vatcheckAPI/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vatcheckapi.com/
- **Vendor API docs:** https://vatcheckapi.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Status](actions/check-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vatcheckAPI/actions/check-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Quota Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Status](actions/check-status.md) | read | Retrieves the current quota status from VatcheckAPI. |

### Vat Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate VAT Number](actions/validate-vat-number.md) | read | Validates a VAT number in VatcheckAPI. |

