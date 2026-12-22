# Finnhub: Search Symbols

Finds symbols in Finnhub by search text.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/search-symbols/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/search-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "e.g. Apple"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/search-symbols/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "e.g. Apple"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Search text. Finnhub accepts a symbol, security name, ISIN, or CUSIP. Example: `e.g. Apple`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exchange` | string | no | Optional exchange limit for symbol search. Example: `e.g. US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "result": {
        "description": "string",
        "displaySymbol": "string",
        "symbol": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `result` | array<object> |  |
| `result.description` | string |  |
| `result.displaySymbol` | string |  |
| `result.symbol` | string |  |
| `result.type` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /search` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-symbols.md) for the provider-specific parameters and requirements.

