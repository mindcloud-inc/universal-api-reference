# <img src="https://images.mindcloud.co/apps/icons/addressfinder_1774887374936.png" alt="Addressfinder logo" width="28" height="28"> Addressfinder: Universal API

Verify addresses, locations, emails, and phone numbers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/addressfinder/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://addressfinder.com
- **Vendor API docs:** https://addressfinder.com/au/docs/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List AU Address Suggestions](actions/list-au-address-suggestions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressfinder/actions/list-au-address-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get AU Address Metadata](actions/get-au-address-metadata.md) | read | Retrieves metadata for an Australian address from Addressfinder. |
| [List AU Address Suggestions](actions/list-au-address-suggestions.md) | read | Finds Australian address suggestions in Addressfinder by partial query. |
| [Verify AU Address](actions/verify-au-address.md) | read | Verifies a full Australian address in Addressfinder. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get AU Location Metadata](actions/get-au-location-metadata.md) | read | Retrieves metadata for an Australian location from Addressfinder. |
| [List AU Location Suggestions](actions/list-au-location-suggestions.md) | read | Finds Australian location suggestions in Addressfinder by partial query. |

