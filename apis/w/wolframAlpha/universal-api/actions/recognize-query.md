# Wolfram Alpha: Recognize Query

Recognizes whether Wolfram Alpha can process a query.

```
POST https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/recognize-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wolfram Alpha `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/recognize-query/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/recognize-query/run', {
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
| `i` | string | yes | Text to evaluate with the Fast Query Recognizer. |
| `mode` | string | no | Recognition mode: Default or Voice. |
| `output` | string | no | Recognizer output format: xml or json. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formula": "string",
      "message": "string",
      "path": "string",
      "query": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formula` | string | Recognized formula or normalized expression. |
| `message` | string | Recognition message. |
| `path` | string | Recognized Wolfram path when available. |
| `query` | string | Original query text. |

## Native endpoint

Through the native Wolfram Alpha API, this operation is `GET https://www.wolframalpha.com/queryrecognizer/query.jsp` (base URL `https://api.wolframalpha.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/recognize-query.md) for the provider-specific parameters and requirements.

