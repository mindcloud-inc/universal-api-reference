# <img src="https://images.mindcloud.co/apps/icons/open-plz_1777566296892.png" alt="OpenPLZ logo" width="28" height="28"> OpenPLZ: Universal API

Public street, postal code, locality, and administrative directory API for Austria, Germany, Liechtenstein, and Switzerland.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openPLZ/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.openplzapi.org
- **Vendor API docs:** https://www.openplzapi.org/en/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Full Text Search Austria](actions/full-text-search-austria.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openPLZ/actions/full-text-search-austria/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchTerm": "Wien Stephansplatz"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Austrian Address Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Full Text Search Austria](actions/full-text-search-austria.md) | read |  |

### Austrian District

| Action | Operation | Description |
| --- | --- | --- |
| [List Austrian Districts by Federal Province](actions/list-austrian-districts-by-federal-province.md) | read |  |

### Austrian Federal Province

| Action | Operation | Description |
| --- | --- | --- |
| [List Austrian Federal Provinces](actions/list-austrian-federal-provinces.md) | read |  |

### Austrian Locality

| Action | Operation | Description |
| --- | --- | --- |
| [Search Austrian Localities](actions/search-austrian-localities.md) | read |  |

### Austrian Municipality

| Action | Operation | Description |
| --- | --- | --- |
| [List Austrian Municipalities by Federal Province](actions/list-austrian-municipalities-by-federal-province.md) | read |  |

### Austrian Street

| Action | Operation | Description |
| --- | --- | --- |
| [Search Austrian Streets](actions/search-austrian-streets.md) | read |  |

### German Address Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Full Text Search Germany](actions/full-text-search-germany.md) | read |  |

### German District

| Action | Operation | Description |
| --- | --- | --- |
| [List German Districts by Federal State](actions/list-german-districts-by-federal-state.md) | read |  |

### German Federal State

| Action | Operation | Description |
| --- | --- | --- |
| [List German Federal States](actions/list-german-federal-states.md) | read |  |

### German Government Region

| Action | Operation | Description |
| --- | --- | --- |
| [List German Government Regions by Federal State](actions/list-german-government-regions-by-federal-state.md) | read |  |

### German Locality

| Action | Operation | Description |
| --- | --- | --- |
| [Search German Localities](actions/search-german-localities.md) | read |  |

### German Municipality

| Action | Operation | Description |
| --- | --- | --- |
| [List German Municipalities by Federal State](actions/list-german-municipalities-by-federal-state.md) | read |  |

### German Street

| Action | Operation | Description |
| --- | --- | --- |
| [Search German Streets](actions/search-german-streets.md) | read |  |

### Liechtenstein Address Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Full Text Search Liechtenstein](actions/full-text-search-liechtenstein.md) | read |  |

### Liechtenstein Commune

| Action | Operation | Description |
| --- | --- | --- |
| [List Liechtenstein Communes](actions/list-liechtenstein-communes.md) | read |  |

### Liechtenstein Locality

| Action | Operation | Description |
| --- | --- | --- |
| [Search Liechtenstein Localities](actions/search-liechtenstein-localities.md) | read |  |

### Liechtenstein Street

| Action | Operation | Description |
| --- | --- | --- |
| [Search Liechtenstein Streets](actions/search-liechtenstein-streets.md) | read |  |

### Swiss Address Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Full Text Search Switzerland](actions/full-text-search-switzerland.md) | read |  |

### Swiss Canton

| Action | Operation | Description |
| --- | --- | --- |
| [List Swiss Cantons](actions/list-swiss-cantons.md) | read |  |

### Swiss Commune

| Action | Operation | Description |
| --- | --- | --- |
| [List Swiss Communes by Canton](actions/list-swiss-communes-by-canton.md) | read |  |

### Swiss District

| Action | Operation | Description |
| --- | --- | --- |
| [List Swiss Districts by Canton](actions/list-swiss-districts-by-canton.md) | read |  |

### Swiss Locality

| Action | Operation | Description |
| --- | --- | --- |
| [List Swiss Localities by Canton](actions/list-swiss-localities-by-canton.md) | read |  |
| [Search Swiss Localities](actions/search-swiss-localities.md) | read |  |

### Swiss Street

| Action | Operation | Description |
| --- | --- | --- |
| [Search Swiss Streets](actions/search-swiss-streets.md) | read |  |

