# DataForSEO: Get Search Volume

Retrieves keyword search volume from DataForSEO.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-search-volume/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForSEO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-search-volume/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-search-volume/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keywords[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keywords[]` | array<string> | yes | Keywords to get search volume for. |
| `location_name` | string | no | Full location name in hierarchical comma-separated format. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language_code` | string | no | Two-letter ISO language code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "competition": "string",
      "competitionIndex": 1,
      "cpc": 1,
      "highTopOfPageBid": 1,
      "keyword": "string",
      "lowTopOfPageBid": 1,
      "monthlySearches": {},
      "searchVolume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `competition` | string | Competition bucket returned by DataForSEO. |
| `competitionIndex` | number | Competition index returned by the provider. |
| `cpc` | number | Average cost-per-click estimate. |
| `highTopOfPageBid` | number | Upper bound of the top-of-page bid estimate. |
| `keyword` | string | Keyword submitted for Google Ads search volume lookup. |
| `lowTopOfPageBid` | number | Lower bound of the top-of-page bid estimate. |
| `monthlySearches` | object | Monthly search volume breakdown keyed by year-month. |
| `searchVolume` | number | Estimated monthly search volume. |

## Native endpoint

Through the native DataForSEO API, this operation is `POST /v3/keywords_data/google_ads/search_volume/live.ai` (base URL `https://api.dataforseo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-search-volume.md) for the provider-specific parameters and requirements.

