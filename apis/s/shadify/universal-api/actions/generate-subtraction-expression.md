# Shadify: Generate Subtraction Expression

Retrieves a random subtraction expression from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-subtraction-expression/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-subtraction-expression/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-subtraction-expression/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `minFirst` | number | no | Optional minimum value for the first number. Default is 1. Default: `1`. |
| `maxFirst` | number | no | Optional maximum value for the first number. Default is 99. Default: `99`. |
| `minSecond` | number | no | Optional minimum value for the second number. Default is 1. Default: `1`. |
| `maxSecond` | number | no | Optional maximum value for the second number. Default is 99. Default: `99`. |
| `negative` | number | no | Optional 0 or 1 value that allows negative subtraction results. Default is 0. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": 1,
      "expression": "string",
      "first": 1,
      "operation": "string",
      "second": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | number | Correct answer. |
| `expression` | string | Expression text. |
| `first` | number | First operand. |
| `operation` | string | Math operator. |
| `second` | number | Second operand. |

## Native endpoint

Through the native Shadify API, this operation is `GET /math/sub` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-subtraction-expression.md) for the provider-specific parameters and requirements.

