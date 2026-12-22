# <img src="https://images.mindcloud.co/apps/icons/world-health-organization_1776364321591.png" alt="World Health Organization logo" width="28" height="28"> World Health Organization: Universal API

Access World Health Organization Global Health Observatory data through WHO's public OData API, including indicators, dimensions, dimension values, regions, countries, and indicator observations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/worldHealthOrganization/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.who.int/
- **Vendor API docs:** https://www.who.int/data/gho/info/gho-odata-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Dimension](actions/get-dimension.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/get-dimension/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dimensionCode": "REGION"
  }
}'
```

## Actions (16)

### Age Group Dimension Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Age Groups](actions/list-age-groups.md) | read | Retrieves age groups from the World Health Organization. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from the World Health Organization. |

### Dimension

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dimension](actions/get-dimension.md) | read | Retrieves a dimension from the World Health Organization. |
| [List Dimensions](actions/list-dimensions.md) | read | Retrieves dimensions from the World Health Organization. |

### Dimension Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Dimension Values](actions/list-dimension-values.md) | read | Retrieves values for a dimension from the World Health Organization. |

### Income Group Dimension Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Income Groups](actions/list-income-groups.md) | read | Retrieves income groups from the World Health Organization. |

### Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Indicator](actions/get-indicator.md) | read | Retrieves an indicator from the World Health Organization. |
| [List Indicators](actions/list-indicators.md) | read | Retrieves indicators from the World Health Organization. |

### Indicator Dimension

| Action | Operation | Description |
| --- | --- | --- |
| [List Indicator Dimensions](actions/list-indicator-dimensions.md) | read | Retrieves indicator dimensions from the World Health Organization. |

### Indicator Observation

| Action | Operation | Description |
| --- | --- | --- |
| [List Indicator Data](actions/list-indicator-data.md) | read | Retrieves data for an indicator from the World Health Organization. |

### Odata Entity Set

| Action | Operation | Description |
| --- | --- | --- |
| [List OData Entity Sets](actions/list-odata-entity-sets.md) | read | Retrieves OData entity sets from the World Health Organization. |

### Publish State

| Action | Operation | Description |
| --- | --- | --- |
| [List Publish States](actions/list-publish-states.md) | read | Retrieves publish states from the World Health Organization. |

### Region Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Region Countries](actions/list-region-countries.md) | read | Retrieves region-country mappings from the World Health Organization. |

### Sex Dimension Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Sex Values](actions/list-sex-values.md) | read | Retrieves sex values from the World Health Organization. |

### Who Region

| Action | Operation | Description |
| --- | --- | --- |
| [List WHO Regions](actions/list-who-regions.md) | read | Retrieves WHO regions from the World Health Organization. |

### Year Dimension Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Year Values](actions/list-year-values.md) | read | Retrieves year values from the World Health Organization. |

