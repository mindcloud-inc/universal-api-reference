# Adyntel: Search LinkedIn Ads by Keyword

Finds LinkedIn ads in Adyntel by keyword.

```
POST https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/search-linked-in-ads-by-keyword/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Adyntel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/search-linked-in-ads-by-keyword/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/search-linked-in-ads-by-keyword/run', {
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
| `keyword` | string | yes | Keyword to search in the LinkedIn Ad Library. Example: `shopify`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ads": [
        {}
      ],
      "continuation_token": "string",
      "has_more": true,
      "total_ads": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ads` | array<object> |  |
| `continuation_token` | string |  |
| `has_more` | boolean |  |
| `total_ads` | number |  |

## Native endpoint

Through the native Adyntel API, this operation is `POST /linkedin-keyword-search` (base URL `https://api.adyntel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-linked-in-ads-by-keyword.md) for the provider-specific parameters and requirements.

