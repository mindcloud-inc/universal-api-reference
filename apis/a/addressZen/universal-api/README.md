# <img src="https://images.mindcloud.co/apps/icons/clip-path-group_1780945465717.png" alt="AddressZen logo" width="28" height="28"> AddressZen: Universal API

AddressZen: Search, verify, and standardize addresses

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/addressZen/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://addresszen.com
- **Vendor API docs:** https://docs.addresszen.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Email Validation](actions/email-validation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressZen/actions/email-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "test@example.com"
  }
}'
```

## Actions (2)

### Email Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Email Validation](actions/email-validation.md) | read | Retrieves email validation details from AddressZen. |

### Phone Number Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Phone Number Validation](actions/phone-number-validation.md) | read | Retrieves phone number validation details from AddressZen. |

