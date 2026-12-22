# EODHD: Get News Word Weights

Retrieves news word weights for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-news-word-weights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-news-word-weights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "s": "AAPL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-news-word-weights/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "s": "AAPL"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `s` | string | yes | Ticker symbol, for example AAPL. Example: `AAPL`. |
| `filterDateFrom` | date | no | Start date for the word-weights date filter in YYYY-MM-DD format. Example: `2025-04-08`. |
| `filterTo` | date | no | End date for the word-weights date filter in YYYY-MM-DD format. Example: `2025-04-16`. |
| `pageLimit` | number | no | Maximum number of word-weight rows to return. Example: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "weight": 1,
      "word": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `weight` | number | Word weight. |
| `word` | string | News word. |

## Native endpoint

Through the native EODHD API, this operation is `GET /news-word-weights` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-news-word-weights.md) for the provider-specific parameters and requirements.

