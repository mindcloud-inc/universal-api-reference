# <img src="https://images.mindcloud.co/apps/icons/images-3_1775067610849.png" alt="Address Auto-Complete by Fetchify logo" width="28" height="28"> Address Auto-Complete by Fetchify: Universal API

Autocomplete and retrieve postal addresses with Fetchify's JSON Address Auto-Complete API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/addressAutoCompleteByFetchify/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fetchify.com
- **Vendor API docs:** https://docs.fetchify.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Supported Countries](actions/list-supported-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressAutoCompleteByFetchify/actions/list-supported-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Find Addresses](actions/find-addresses.md) | read | Finds address matches in Fetchify by search query. |
| [Retrieve Address](actions/retrieve-address.md) | read | Retrieves a full address from Fetchify by address ID. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Countries](actions/list-supported-countries.md) | read | Retrieves supported address countries from Fetchify. |

