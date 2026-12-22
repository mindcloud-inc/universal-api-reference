# SearchApi: Search Finance



```
POST https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-finance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SearchApi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-finance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "TSLA:NASDAQ"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-finance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "TSLA:NASDAQ"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Example: `TSLA:NASDAQ`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "compareTo": [
        {}
      ],
      "discoverMore": [
        {}
      ],
      "graph": [
        {}
      ],
      "markets": {},
      "searchMetadata": {},
      "searchParameters": {},
      "summary": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `compareTo` | array<object> |  |
| `discoverMore` | array<object> |  |
| `graph` | array<object> |  |
| `markets` | object |  |
| `searchMetadata` | object |  |
| `searchParameters` | object |  |
| `summary` | object |  |

## Native endpoint

Through the native SearchApi API, this operation is `GET /search` (base URL `https://www.searchapi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-finance.md) for the provider-specific parameters and requirements.

