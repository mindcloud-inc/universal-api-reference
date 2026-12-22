# Finnhub: Get News Sentiment

Retrieves news sentiment from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-news-sentiment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-news-sentiment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "e.g. AAPL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-news-sentiment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "e.g. AAPL"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | US company symbol for news sentiment, such as AAPL. Example: `e.g. AAPL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "buzz": {
        "articlesInLastWeek": 1,
        "buzz": 1,
        "weeklyAverage": 1
      },
      "companyNewsScore": 1,
      "sectorAverageBullishPercent": 1,
      "sectorAverageNewsScore": 1,
      "sentiment": {
        "bearishPercent": 1,
        "bullishPercent": 1
      },
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `buzz.articlesInLastWeek` | number |  |
| `buzz.buzz` | number |  |
| `buzz.weeklyAverage` | number |  |
| `companyNewsScore` | number |  |
| `sectorAverageBullishPercent` | number |  |
| `sectorAverageNewsScore` | number |  |
| `sentiment.bearishPercent` | number |  |
| `sentiment.bullishPercent` | number |  |
| `symbol` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /news-sentiment` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-news-sentiment.md) for the provider-specific parameters and requirements.

