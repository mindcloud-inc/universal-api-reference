# <img src="https://images.mindcloud.co/apps/icons/harry-potter_1775755826512.png" alt="Harry Potter logo" width="28" height="28"> Harry Potter: Universal API

Public Harry Potter API with character, house, student, staff, and spell lookup actions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/harryPotter/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hp-api.onrender.com/
- **Vendor API docs:** https://hp-api.onrender.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Character By ID](actions/get-character-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harryPotter/actions/get-character-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "e.g. 9e3f7ce4-b9a7-4244-b709-dae5c1f1d4a8"
  }
}'
```

## Actions (6)

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character By ID](actions/get-character-by-id.md) | read | Retrieves a Harry Potter character by ID. |
| [List Characters](actions/list-characters.md) | read | Retrieves Harry Potter characters. |
| [List Characters By House](actions/list-characters-by-house.md) | read | Retrieves Harry Potter characters by Hogwarts house. |
| [List Staff](actions/list-staff.md) | read | Retrieves Harry Potter staff characters. |
| [List Students](actions/list-students.md) | read | Retrieves Harry Potter student characters. |

### Spell

| Action | Operation | Description |
| --- | --- | --- |
| [List Spells](actions/list-spells.md) | read | Retrieves Harry Potter spells. |

