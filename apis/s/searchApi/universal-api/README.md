# <img src="https://images.mindcloud.co/apps/icons/search-api_1775755323603.png" alt="SearchApi logo" width="28" height="28"> SearchApi: Universal API

Search Google, maps, news, shopping, and other SearchApi results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/searchApi/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.searchapi.io
- **Vendor API docs:** https://www.searchapi.io/docs/google

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Reviews](actions/get-product-reviews.md) | read |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Search Forums](actions/search-forums.md) | read |  |

### Directions Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Directions](actions/get-directions.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Search Patents](actions/search-patents.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Search Videos](actions/search-videos.md) | read |  |

### Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Images](actions/search-images.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Search Jobs](actions/search-jobs.md) | read |  |

### Journeys

| Action | Operation | Description |
| --- | --- | --- |
| [Search Flights](actions/search-flights.md) | read |  |

### Keywords

| Action | Operation | Description |
| --- | --- | --- |
| [Get Autocomplete Suggestions](actions/get-autocomplete-suggestions.md) | read |  |
| [Search Trends](actions/search-trends.md) | read |  |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Search Scholar](actions/search-scholar.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Search Hotels](actions/search-hotels.md) | read |  |

### Map Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Map Photos](actions/get-map-photos.md) | read |  |

### Map Place

| Action | Operation | Description |
| --- | --- | --- |
| [Get Map Place](actions/get-map-place.md) | read |  |

### Map Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Maps](actions/search-maps.md) | read |  |

### Map Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get Map Reviews](actions/get-map-reviews.md) | read |  |

### News Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search News](actions/search-news.md) | read |  |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Offers](actions/get-product-offers.md) | read |  |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Search Finance](actions/search-finance.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |
| [Get Product Specs](actions/get-product-specs.md) | read |  |

### Shopping Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Shopping](actions/search-shopping.md) | read |  |

### Web Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Web](actions/search-web.md) | read |  |

