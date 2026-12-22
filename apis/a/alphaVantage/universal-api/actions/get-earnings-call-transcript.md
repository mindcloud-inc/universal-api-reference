# Alpha Vantage: Get Earnings Call Transcript

Retrieves an earnings call transcript from Alpha Vantage.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-earnings-call-transcript/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha Vantage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-earnings-call-transcript/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "quarter": "string",
    "symbol": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-earnings-call-transcript/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "quarter": "string",
      "symbol": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `quarter` | string | yes | Query parameter $key for EARNINGS_CALL_TRANSCRIPT. |
| `symbol` | string | yes | Query parameter $key for EARNINGS_CALL_TRANSCRIPT. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Information": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Information` | string |  |

## Native endpoint

Through the native Alpha Vantage API, this operation is `GET /query` (base URL `https://www.alphavantage.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-earnings-call-transcript.md) for the provider-specific parameters and requirements.

