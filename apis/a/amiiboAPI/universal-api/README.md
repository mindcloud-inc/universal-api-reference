# <img src="https://images.mindcloud.co/apps/icons/amiibo_1785427013862.png" alt="Amiibo API logo" width="28" height="28"> Amiibo API: Universal API

Browse archived AmiiboAPI catalog and metadata. Provider host is currently unavailable; retest before use.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/amiiboAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://github.com/N3evin/AmiiboAPI
- **Vendor API docs:** https://github.com/N3evin/AmiiboAPI

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Amiibo by ID](actions/get-amiibo-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/get-amiibo-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (12)

### Amiibo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amiibo by ID](actions/get-amiibo-by-id.md) | read |  |
| [Get Detailed Amiibo by Head and Tail](actions/get-detailed-amiibo-by-head-and-tail.md) | read |  |
| [Search Amiibo](actions/search-amiibo.md) | read |  |

### Amiibo Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amiibo Series by Key](actions/get-amiibo-series-by-key.md) | read |  |
| [List Amiibo Series](actions/list-amiibo-series.md) | read |  |

### Amiibo Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amiibo Type by Key](actions/get-amiibo-type-by-key.md) | read |  |
| [List Amiibo Type](actions/list-amiibo-type.md) | read |  |

### Amiibo Update

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amiibo Last Updated](actions/get-amiibo-last-updated.md) | read |  |

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character by Key](actions/get-character-by-key.md) | read |  |
| [List Character](actions/list-character.md) | read |  |

### Game Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Game Series by Key](actions/get-game-series-by-key.md) | read |  |
| [List Game Series](actions/list-game-series.md) | read |  |

