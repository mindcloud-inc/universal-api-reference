# <img src="https://images.mindcloud.co/apps/icons/favicon-17_1775513768171.png" alt="Poper logo" width="28" height="28"> Poper: Universal API

Build AI-powered popups and widgets to increase onsite engagement, capture leads, and boost conversions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/poper/latest
- **Category:** Marketing
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.poper.ai/
- **Vendor API docs:** https://support.poper.ai/en/collections/10876722-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poper/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Authenticated User

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Key](actions/verify-api-key.md) | read | Verifies a Poper API key and retrieves the account email. |

### Popup

| Action | Operation | Description |
| --- | --- | --- |
| [List Popups](actions/list-popups.md) | read | Retrieves all popups from your Poper account. |

### Popup Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Popup Responses](actions/list-popup-responses.md) | read | Retrieves responses for a specific Poper popup. |

