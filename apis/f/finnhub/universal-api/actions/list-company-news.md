# Finnhub: List Company News

Retrieves company news from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-company-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-company-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "e.g. AAPL",
    "from": "2026-04-07",
    "to": "2026-04-14"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-company-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "e.g. AAPL",
      "from": "2026-04-07",
      "to": "2026-04-14"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | Company symbol for news, such as AAPL. Example: `e.g. AAPL`. |
| `from` | string | yes | Start date in YYYY-MM-DD format. Example: `2026-04-07`. |
| `to` | string | yes | End date in YYYY-MM-DD format. Example: `2026-04-14`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "datetime": 1,
      "headline": "string",
      "id": 1,
      "image": "string",
      "related": "string",
      "source": "string",
      "summary": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `datetime` | number |  |
| `headline` | string |  |
| `id` | number |  |
| `image` | string |  |
| `related` | string |  |
| `source` | string |  |
| `summary` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /company-news` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-news.md) for the provider-specific parameters and requirements.

