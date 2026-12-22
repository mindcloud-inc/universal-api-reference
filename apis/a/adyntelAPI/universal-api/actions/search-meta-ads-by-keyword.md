# Adyntel: Search Meta Ads by Keyword

Finds Meta ads in Adyntel by keyword.

```
POST https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/search-meta-ads-by-keyword/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Adyntel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/search-meta-ads-by-keyword/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "shopify"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/search-meta-ads-by-keyword/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyword": "shopify"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | yes | Keyword to search in the Meta Ad Library. Default: `shopify`. Example: `shopify`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_status": "string",
      "ad_type": "string",
      "continuation_token": "string",
      "country_code": "string",
      "is_result_complete": true,
      "media_types": "string",
      "number_of_ads": 1,
      "platform": "string",
      "query": "string",
      "results": [
        {}
      ],
      "search_type": "string",
      "start_max_date": "string",
      "start_min_date": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_status` | string |  |
| `ad_type` | string |  |
| `continuation_token` | string |  |
| `country_code` | string |  |
| `is_result_complete` | boolean |  |
| `media_types` | string |  |
| `number_of_ads` | number |  |
| `platform` | string |  |
| `query` | string |  |
| `results` | array<object> |  |
| `search_type` | string |  |
| `start_max_date` | string |  |
| `start_min_date` | string |  |

## Native endpoint

Through the native Adyntel API, this operation is `POST /facebook_ad_search` (base URL `https://api.adyntel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-meta-ads-by-keyword.md) for the provider-specific parameters and requirements.

