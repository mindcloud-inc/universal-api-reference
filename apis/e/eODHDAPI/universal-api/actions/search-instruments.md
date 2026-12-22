# EODHD: Search Instruments

Finds instruments in EODHD API by keyword.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/search-instruments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/search-instruments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Apple"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/search-instruments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Apple"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query text for ticker, company, ETF, fund, or index lookup. Example: `Apple`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Code": "string",
      "Country": "string",
      "Currency": "string",
      "Exchange": "string",
      "ISIN": "string",
      "Name": "Ava Chen",
      "previousClose": 1,
      "previousCloseDate": "2026-05-07T12:00:00.000Z",
      "Type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Code` | string | Instrument code. |
| `Country` | string | Country name. |
| `Currency` | string | Trading currency. |
| `Exchange` | string | Exchange code. |
| `ISIN` | string | ISIN when available. |
| `Name` | string | Instrument name. |
| `previousClose` | number | Previous close price when returned. |
| `previousCloseDate` | date | Previous close date when returned. |
| `Type` | string | Instrument type. |

## Native endpoint

Through the native EODHD API, this operation is `GET /search/{query}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-instruments.md) for the provider-specific parameters and requirements.

