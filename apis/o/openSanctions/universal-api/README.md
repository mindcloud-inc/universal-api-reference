# <img src="https://images.mindcloud.co/apps/icons/open-sanctions_1777911453483.png" alt="OpenSanctions logo" width="28" height="28"> OpenSanctions: Universal API

OpenSanctions provides sanctions, politically exposed person, and other risk data for screening people, companies, and other entities through a hosted API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openSanctions/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.opensanctions.org/
- **Vendor API docs:** https://api.opensanctions.org/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Entity](actions/get-entity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/get-entity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity_id": "Q7747"
  }
}'
```

## Actions (11)

### Adjacent Entity

| Action | Operation | Description |
| --- | --- | --- |
| [List Adjacent Entities](actions/list-adjacent-entities.md) | read |  |
| [List Adjacent Entities By Property](actions/list-adjacent-entities-by-property.md) | read |  |

### Algorithm

| Action | Operation | Description |
| --- | --- | --- |
| [List Matching Algorithms](actions/list-matching-algorithms.md) | read |  |

### Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Catalog](actions/get-data-catalog.md) | read |  |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity](actions/get-entity.md) | read |  |
| [Search Entities](actions/search-entities.md) | read |  |

### Entity Match

| Action | Operation | Description |
| --- | --- | --- |
| [Match Entity By Example](actions/match-entity-by-example.md) | read |  |

### Reconciliation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reconciliation Manifest](actions/get-reconciliation-manifest.md) | read |  |

### Statement

| Action | Operation | Description |
| --- | --- | --- |
| [List Entity Statements](actions/list-entity-statements.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Health](actions/check-api-health.md) | read |  |
| [Check Search Index Readiness](actions/check-search-index-readiness.md) | read |  |

