# <img src="https://images.mindcloud.co/apps/icons/d-d5e_1785420682653.png" alt="D&D 5e logo" width="28" height="28"> D&D 5e: Universal API

D&D 5e through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dD5e/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Class](actions/get-classe.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dD5e/actions/get-classe/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "index": "string"
  }
}'
```

## Actions (13)

### Classe

| Action | Operation | Description |
| --- | --- | --- |
| [Get Class](actions/get-classe.md) | read |  |
| [List Classes](actions/list-classes.md) | read |  |

### Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Condition](actions/get-condition.md) | read |  |
| [List Conditions](actions/list-conditions.md) | read |  |

### Equipmen

| Action | Operation | Description |
| --- | --- | --- |
| [Get Equipment](actions/get-equipmen.md) | read |  |
| [List Equipment](actions/list-equipment.md) | read |  |

### Monster

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monster](actions/get-monster.md) | read |  |
| [List Monsters](actions/list-monsters.md) | read |  |

### Race

| Action | Operation | Description |
| --- | --- | --- |
| [Get Race](actions/get-race.md) | read |  |
| [List Races](actions/list-races.md) | read |  |

### Resource Index

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Index](actions/get-resource-index.md) | read |  |

### Spell

| Action | Operation | Description |
| --- | --- | --- |
| [Get Spell](actions/get-spell.md) | read |  |
| [List Spells](actions/list-spells.md) | read |  |

