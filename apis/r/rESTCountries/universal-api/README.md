# <img src="https://images.mindcloud.co/apps/icons/r-estcountries_1776080001966.png" alt="REST Countries logo" width="28" height="28"> REST Countries: Universal API

Public reference API for country, region, language, currency, and geographic metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rESTCountries/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://restcountries.com/
- **Vendor API docs:** https://restcountries.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Country Names and Flags](actions/list-country-names-and-flags.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-flags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country by Code](actions/get-country-by-code.md) | read |  |
| [Get Country by Full Name](actions/get-country-by-full-name.md) | read |  |
| [Get Country Currencies by Code](actions/get-country-currencies-by-code.md) | read |  |
| [Get Country Languages by Code](actions/get-country-languages-by-code.md) | read |  |
| [Get Country Population by Code](actions/get-country-population-by-code.md) | read |  |
| [List All Countries](actions/list-all-countries.md) | read |  |
| [List Countries by Region](actions/list-countries-by-region.md) | read |  |
| [List Countries by Subregion](actions/list-countries-by-subregion.md) | read |  |
| [List Country Areas](actions/list-country-areas.md) | read |  |
| [List Country Borders](actions/list-country-borders.md) | read |  |
| [List Country Calling Codes](actions/list-country-calling-codes.md) | read |  |
| [List Country Car Side Rules](actions/list-country-car-side-rules.md) | read |  |
| [List Country Continents](actions/list-country-continents.md) | read |  |
| [List Country Currencies](actions/list-country-currencies.md) | read |  |
| [List Country Languages](actions/list-country-languages.md) | read |  |
| [List Country Maps](actions/list-country-maps.md) | read |  |
| [List Country Names and Capitals](actions/list-country-names-and-capitals.md) | read |  |
| [List Country Names and Codes](actions/list-country-names-and-codes.md) | read |  |
| [List Country Names and Flags](actions/list-country-names-and-flags.md) | read |  |
| [List Country Populations](actions/list-country-populations.md) | read |  |
| [List Country Start of Week](actions/list-country-start-of-week.md) | read |  |
| [List Country Timezones](actions/list-country-timezones.md) | read |  |
| [List Country Top Level Domains](actions/list-country-top-level-domains.md) | read |  |
| [List Independent Countries](actions/list-independent-countries.md) | read |  |
| [Search Countries by Capital](actions/search-countries-by-capital.md) | read |  |
| [Search Countries by Currency](actions/search-countries-by-currency.md) | read |  |
| [Search Countries by Demonym](actions/search-countries-by-demonym.md) | read |  |
| [Search Countries by Language](actions/search-countries-by-language.md) | read |  |
| [Search Countries by Name](actions/search-countries-by-name.md) | read |  |
| [Search Countries by Translation](actions/search-countries-by-translation.md) | read |  |

