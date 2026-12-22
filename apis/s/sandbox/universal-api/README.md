# <img src="https://images.mindcloud.co/apps/icons/sandbox_1776256325807.png" alt="Sandbox logo" width="28" height="28"> Sandbox: Universal API

Verify tax IDs, fetch GST records, and run KYC workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sandbox/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sandbox.co.in
- **Vendor API docs:** https://developer.sandbox.co.in/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search GSTIN](actions/search-gstin.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sandbox/actions/search-gstin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gstin": "string"
  }
}'
```

## Actions (2)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read | Retrieves a JWT access token from Sandbox. |
| [Search GSTIN](actions/search-gstin.md) | read | Retrieves GST registration details from Sandbox by GSTIN. |

