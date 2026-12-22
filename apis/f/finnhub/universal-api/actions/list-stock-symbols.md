# Finnhub: List Stock Symbols

Retrieves stock symbols from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-stock-symbols/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-stock-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchange": "e.g. US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-stock-symbols/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exchange": "e.g. US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exchange` | string | yes | Exchange code for supported stock symbols, such as US. Example: `e.g. US`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mic` | string | no | Optional MIC code filter. Example: `e.g. XNAS`. |
| `securityType` | string | no | Optional security type filter using OpenFIGI security type values. Example: `e.g. Common Stock`. |
| `currency` | string | no | Optional currency filter. Example: `e.g. USD`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "description": "string",
      "displaySymbol": "string",
      "figi": "string",
      "figiComposite": "string",
      "isin": "string",
      "mic": "string",
      "shareClassFIGI": "string",
      "symbol": "string",
      "symbol2": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `description` | string |  |
| `displaySymbol` | string |  |
| `figi` | string |  |
| `figiComposite` | string |  |
| `isin` | string |  |
| `mic` | string |  |
| `shareClassFIGI` | string |  |
| `symbol` | string |  |
| `symbol2` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /stock/symbol` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stock-symbols.md) for the provider-specific parameters and requirements.

