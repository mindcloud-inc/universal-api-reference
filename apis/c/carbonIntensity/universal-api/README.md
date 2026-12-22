# <img src="https://images.mindcloud.co/apps/icons/157384_1781291789417.png" alt="Carbon Intensity logo" width="28" height="28"> Carbon Intensity: Universal API

Public UK National Energy System Operator carbon intensity and generation mix data for national and regional forecasting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/carbonIntensity/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://api.carbonintensity.org.uk/
- **Vendor API docs:** https://api.carbonintensity.org.uk/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Carbon Intensity](actions/get-current-carbon-intensity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-current-carbon-intensity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Carbon Intensity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Carbon Intensity Between Times](actions/get-carbon-intensity-between-times.md) | read | Retrieves carbon intensity between two specified datetimes. |
| [Get Carbon Intensity By Date](actions/get-carbon-intensity-by-date.md) | read | Retrieves carbon intensity for a specific date. |
| [Get Carbon Intensity By Date and Settlement Period](actions/get-carbon-intensity-by-date-and-settlement-period.md) | read | Retrieves carbon intensity for a date and settlement period. |
| [Get Carbon Intensity Factors](actions/get-carbon-intensity-factors.md) | read | Retrieves carbon intensity factors for fuel types. |
| [Get Carbon Intensity Forward 24 Hours](actions/get-carbon-intensity-forward24-hours.md) | read | Retrieves carbon intensity for 24 hours after a datetime. |
| [Get Carbon Intensity Forward 48 Hours](actions/get-carbon-intensity-forward48-hours.md) | read | Retrieves carbon intensity for 48 hours after a datetime. |
| [Get Carbon Intensity From Time](actions/get-carbon-intensity-from-time.md) | read | Retrieves carbon intensity from a specific datetime. |
| [Get Carbon Intensity Previous 24 Hours](actions/get-carbon-intensity-previous24-hours.md) | read | Retrieves carbon intensity for 24 hours before a datetime. |
| [Get Carbon Intensity Statistics](actions/get-carbon-intensity-statistics.md) | read | Retrieves carbon intensity statistics between two specified datetimes. |
| [Get Carbon Intensity Statistics By Block](actions/get-carbon-intensity-statistics-by-block.md) | read | Retrieves block-based carbon intensity statistics between two datetimes. |
| [Get Current Carbon Intensity](actions/get-current-carbon-intensity.md) | read | Retrieves current carbon intensity for Great Britain. |
| [Get Today Carbon Intensity](actions/get-today-carbon-intensity.md) | read | Retrieves today's carbon intensity for Great Britain. |

### Generation Mix

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Generation Mix](actions/get-current-generation-mix.md) | read | Retrieves the current generation mix for Great Britain. |
| [Get Generation Mix Between Times](actions/get-generation-mix-between-times.md) | read | Retrieves generation mix between two specified datetimes. |
| [Get Generation Mix Previous 24 Hours](actions/get-generation-mix-previous24-hours.md) | read | Retrieves generation mix for 24 hours before a datetime. |

### Regional Carbon Intensity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Regional Carbon Intensity](actions/get-current-regional-carbon-intensity.md) | read | Retrieves current carbon intensity for Great Britain regions. |
| [Get Regional Carbon Intensity Between Times](actions/get-regional-carbon-intensity-between-times.md) | read | Retrieves regional carbon intensity between two specified datetimes. |
| [Get Regional Carbon Intensity Between Times By Postcode](actions/get-regional-carbon-intensity-between-times-by-postcode.md) | read | Retrieves regional carbon intensity between datetimes by postcode. |
| [Get Regional Carbon Intensity Between Times By Region ID](actions/get-regional-carbon-intensity-between-times-by-region-id.md) | read | Retrieves regional carbon intensity between datetimes by region. |
| [Get Regional Carbon Intensity By Postcode](actions/get-regional-carbon-intensity-by-postcode.md) | read | Retrieves current regional carbon intensity for a postcode. |
| [Get Regional Carbon Intensity By Region ID](actions/get-regional-carbon-intensity-by-region-id.md) | read | Retrieves current regional carbon intensity for a region. |
| [Get Regional Carbon Intensity Forward 24 Hours](actions/get-regional-carbon-intensity-forward24-hours.md) | read | Retrieves 24-hour regional carbon intensity after a datetime. |
| [Get Regional Carbon Intensity Forward 24 Hours By Postcode](actions/get-regional-carbon-intensity-forward24-hours-by-postcode.md) | read | Retrieves 24-hour regional carbon intensity after a datetime by postcode. |
| [Get Regional Carbon Intensity Forward 24 Hours By Region ID](actions/get-regional-carbon-intensity-forward24-hours-by-region-id.md) | read | Retrieves 24-hour regional carbon intensity after a datetime by region. |
| [Get Regional Carbon Intensity Forward 48 Hours](actions/get-regional-carbon-intensity-forward48-hours.md) | read | Retrieves 48-hour regional carbon intensity after a datetime. |
| [Get Regional Carbon Intensity Forward 48 Hours By Postcode](actions/get-regional-carbon-intensity-forward48-hours-by-postcode.md) | read | Retrieves 48-hour regional carbon intensity after a datetime by postcode. |
| [Get Regional Carbon Intensity Forward 48 Hours By Region ID](actions/get-regional-carbon-intensity-forward48-hours-by-region-id.md) | read | Retrieves 48-hour regional carbon intensity after a datetime by region. |
| [Get Regional Carbon Intensity Previous 24 Hours](actions/get-regional-carbon-intensity-previous24-hours.md) | read | Retrieves 24-hour regional carbon intensity before a datetime. |
| [Get Regional Carbon Intensity Previous 24 Hours By Postcode](actions/get-regional-carbon-intensity-previous24-hours-by-postcode.md) | read | Retrieves 24-hour regional carbon intensity before a datetime by postcode. |
| [Get Regional Carbon Intensity Previous 24 Hours By Region ID](actions/get-regional-carbon-intensity-previous24-hours-by-region-id.md) | read | Retrieves 24-hour regional carbon intensity before a datetime by region. |

