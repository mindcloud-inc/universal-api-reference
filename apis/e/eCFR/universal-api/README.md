# <img src="https://images.mindcloud.co/apps/icons/e-cfr_1777482228667.png" alt="eCFR logo" width="28" height="28"> eCFR: Universal API

Access the Electronic Code of Federal Regulations, including title metadata, agency metadata, search results, corrections, version history, structure, ancestry, and full title content from the public eCFR API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eCFR/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ecfr.gov
- **Vendor API docs:** https://www.ecfr.gov/developers/documentation/api/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Titles](actions/list-titles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/list-titles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Agency

| Action | Operation | Description |
| --- | --- | --- |
| [List Agencies](actions/list-agencies.md) | read | Retrieves a list of agencies from eCFR. |

### Cfr Ancestry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Title Ancestry](actions/get-title-ancestry.md) | read | Retrieves the ancestry for a title from eCFR. |

### Cfr Structure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Title Structure](actions/get-title-structure.md) | read | Retrieves a title structure from eCFR. |

### Cfr Title

| Action | Operation | Description |
| --- | --- | --- |
| [List Titles](actions/list-titles.md) | read | Retrieves a list of titles from eCFR. |

### Cfr Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Title Versions](actions/list-title-versions.md) | read | Retrieves the available versions for a title from eCFR. |

### Cfr Xml Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Full Title XML](actions/get-full-title-xml.md) | read | Retrieves the full XML for a title from eCFR. |

### Correction

| Action | Operation | Description |
| --- | --- | --- |
| [List Corrections](actions/list-corrections.md) | read | Retrieves a list of corrections from eCFR. |

### Daily Search Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Search Counts](actions/get-daily-search-counts.md) | read | Retrieves daily search result counts from eCFR. |

### Hierarchy Search Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hierarchy Search Counts](actions/get-hierarchy-search-counts.md) | read | Retrieves search result counts by hierarchy from eCFR. |

### Imported Cfr Title

| Action | Operation | Description |
| --- | --- | --- |
| [List Imported Titles](actions/list-imported-titles.md) | read | Retrieves a list of imported titles from eCFR. |

### Search Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Search Results](actions/count-search-results.md) | read | Retrieves the count of search results from eCFR. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Regulations](actions/search-regulations.md) | read | Searches regulations in eCFR by keyword. |

### Search Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Suggestions](actions/get-search-suggestions.md) | read | Retrieves search suggestions for a query from eCFR. |

### Search Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Search Results](actions/summarize-search-results.md) | read | Retrieves summary details for search results from eCFR. |

### Title Search Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Title Search Counts](actions/get-title-search-counts.md) | read | Retrieves search result counts by title from eCFR. |

