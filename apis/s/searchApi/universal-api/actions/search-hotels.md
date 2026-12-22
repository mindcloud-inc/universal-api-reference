# SearchApi: Search Hotels



```
POST https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-hotels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SearchApi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-hotels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "Hotels in Manhattan New York",
    "checkInDate": "2026-04-16",
    "checkOutDate": "2026-04-23"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-hotels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "Hotels in Manhattan New York",
      "checkInDate": "2026-04-16",
      "checkOutDate": "2026-04-23"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Example: `Hotels in Manhattan New York`. |
| `checkInDate` | string | yes | Example: `2026-04-16`. |
| `checkOutDate` | string | yes | Example: `2026-04-23`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brands": [
        {}
      ],
      "pagination": {},
      "properties": [
        {}
      ],
      "searchInformation": {},
      "searchMetadata": {},
      "searchParameters": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brands` | array<object> |  |
| `pagination` | object |  |
| `properties` | array<object> |  |
| `searchInformation` | object |  |
| `searchMetadata` | object |  |
| `searchParameters` | object |  |

## Native endpoint

Through the native SearchApi API, this operation is `GET /search` (base URL `https://www.searchapi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-hotels.md) for the provider-specific parameters and requirements.

