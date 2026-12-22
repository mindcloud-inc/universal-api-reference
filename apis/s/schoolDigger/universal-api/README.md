# <img src="https://images.mindcloud.co/apps/icons/favicon-developer-schiphol-nl-48x48_1777546432948.png" alt="SchoolDigger logo" width="28" height="28"> SchoolDigger: Universal API

Access K-12 school and district directory, ranking, demographic, test score, finance, and autocomplete data from SchoolDigger.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/schoolDigger/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.schooldigger.com
- **Vendor API docs:** https://developer.schooldigger.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Autocomplete Districts](actions/autocomplete-districts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schoolDigger/actions/autocomplete-districts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

## Actions (8)

### District

| Action | Operation | Description |
| --- | --- | --- |
| [Get District](actions/get-district.md) | read | Retrieves a district from SchoolDigger. |
| [Search Districts](actions/search-districts.md) | read | Finds districts in SchoolDigger by search criteria. |

### District Autocomplete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Districts](actions/autocomplete-districts.md) | read | Finds district matches in SchoolDigger by partial search text. |

### District Ranking

| Action | Operation | Description |
| --- | --- | --- |
| [List District Rankings](actions/list-district-rankings.md) | read | Retrieves district rankings from SchoolDigger. |

### School

| Action | Operation | Description |
| --- | --- | --- |
| [Get School](actions/get-school.md) | read | Retrieves a school from SchoolDigger. |
| [Search Schools](actions/search-schools.md) | read | Finds schools in SchoolDigger by search criteria. |

### School Autocomplete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Schools](actions/autocomplete-schools.md) | read | Finds school matches in SchoolDigger by partial search text. |

### School Ranking

| Action | Operation | Description |
| --- | --- | --- |
| [List School Rankings](actions/list-school-rankings.md) | read | Retrieves school rankings from SchoolDigger. |

