# Wolfram Alpha: Get Spoken Result

Retrieves a spoken-style text answer from Wolfram Alpha.

```
POST https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/get-spoken-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wolfram Alpha `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/get-spoken-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "i": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/get-spoken-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "i": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `i` | string | yes | Question or expression to answer in spoken sentence form. |
| `timeout` | number | no | Maximum processing time in seconds. |
| `units` | string | no | Measurement system to use: metric or imperial. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "query": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `query` | string | Original query text. |
| `result` | string | Spoken plain-text answer returned by Wolfram\|Alpha. |

## Native endpoint

Through the native Wolfram Alpha API, this operation is `GET /v1/spoken` (base URL `https://api.wolframalpha.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-spoken-result.md) for the provider-specific parameters and requirements.

