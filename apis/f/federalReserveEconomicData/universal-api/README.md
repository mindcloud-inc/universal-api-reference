# <img src="https://images.mindcloud.co/apps/icons/federal-reserve-economic-data_1777478716020.png" alt="Federal Reserve Economic Data logo" width="28" height="28"> Federal Reserve Economic Data: Universal API

FRED is the Federal Reserve Bank of St. Louis API for querying Federal Reserve Economic Data and ALFRED economic time series over HTTPS in XML or JSON.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/federalReserveEconomicData/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fred.stlouisfed.org
- **Vendor API docs:** https://fred.stlouisfed.org/docs/api/fred/overview.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sources](actions/list-sources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/federalReserveEconomicData/actions/list-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Federal Reserve Economic Data. |
| [List Category Children](actions/list-category-children.md) | read | Retrieves child categories from Federal Reserve Economic Data. |
| [List Related Categories](actions/list-related-categories.md) | read | Retrieves related categories from Federal Reserve Economic Data. |
| [List Series Categories](actions/list-series-categories.md) | read | Retrieves categories for a series from Federal Reserve Economic Data. |

### Observation

| Action | Operation | Description |
| --- | --- | --- |
| [List Series Observations](actions/list-series-observations.md) | read | Retrieves series observations from Federal Reserve Economic Data. |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [Get Release](actions/get-release.md) | read | Retrieves a release from Federal Reserve Economic Data. |
| [Get Series Release](actions/get-series-release.md) | read | Retrieves the release for a series from Federal Reserve Economic Data. |
| [List Releases](actions/list-releases.md) | read | Retrieves releases from Federal Reserve Economic Data. |
| [List Source Releases](actions/list-source-releases.md) | read | Retrieves releases for a source from Federal Reserve Economic Data. |

### Release Date

| Action | Operation | Description |
| --- | --- | --- |
| [List Release Dates](actions/list-release-dates.md) | read | Retrieves release dates from Federal Reserve Economic Data. |
| [List Release Dates For Release](actions/list-release-dates-for-release.md) | read | Retrieves release dates for a release from Federal Reserve Economic Data. |

### Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Series](actions/get-series.md) | read | Retrieves a series from Federal Reserve Economic Data. |
| [List Category Series](actions/list-category-series.md) | read | Retrieves series for a category from Federal Reserve Economic Data. |
| [List Release Series](actions/list-release-series.md) | read | Retrieves series for a release from Federal Reserve Economic Data. |
| [List Series Updates](actions/list-series-updates.md) | read | Retrieves series updates from Federal Reserve Economic Data. |
| [Search Series](actions/search-series.md) | read | Finds series in Federal Reserve Economic Data by search text. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Source](actions/get-source.md) | read | Retrieves a source from Federal Reserve Economic Data. |
| [List Release Sources](actions/list-release-sources.md) | read | Retrieves sources for a release from Federal Reserve Economic Data. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from Federal Reserve Economic Data. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Category Tags](actions/list-category-tags.md) | read | Retrieves category tags from Federal Reserve Economic Data. |

