# <img src="https://images.mindcloud.co/apps/icons/w3w-symbol-rgb-red-1_1777582168517.png" alt="What3Words logo" width="28" height="28"> What3Words: Universal API

Convert between what3words addresses and geographic coordinates, suggest valid three-word addresses, inspect grid sections, and list supported address languages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/what3Words/latest
- **Category:** Support / Field Service
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://what3words.com
- **Vendor API docs:** https://developer.what3words.com/public-api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Available what3words Languages](actions/list-available-what3words-languages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/what3Words/actions/list-available-what3words-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Grid Section

| Action | Operation | Description |
| --- | --- | --- |
| [Get what3words Grid Section](actions/get-what3words-grid-section.md) | read | Retrieves a what3words grid section by bounding box. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Available what3words Languages](actions/list-available-what3words-languages.md) | read | Lists available what3words languages for 3 word addresses. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Convert what3words Address to Coordinates](actions/convert-what3words-address-to-coordinates.md) | read | Retrieves coordinates from a what3words address. |

### What3words Address

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Coordinates to what3words Address](actions/convert-coordinates-to-what3words-address.md) | read | Retrieves a what3words address from coordinates. |

### What3words Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest what3words Addresses](actions/suggest-what3words-addresses.md) | read | Finds suggested what3words addresses from text input. |

