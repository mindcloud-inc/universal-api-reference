# <img src="https://images.mindcloud.co/apps/icons/harry-potter-api_1785420663284.png" alt="Harry Potter API logo" width="28" height="28"> Harry Potter API: Universal API

Get Harry Potter characters and spells

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/harryPotterAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://hp-api.onrender.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Character](actions/get-character.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harryPotterAPI/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (6)

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character](actions/get-character.md) | read |  |
| [List Characters](actions/list-characters.md) | read |  |
| [List Characters by House](actions/list-characters-by-house.md) | read |  |
| [List Staff](actions/list-staff.md) | read |  |
| [List Students](actions/list-students.md) | read |  |

### Spell

| Action | Operation | Description |
| --- | --- | --- |
| [List Spells](actions/list-spells.md) | read |  |

