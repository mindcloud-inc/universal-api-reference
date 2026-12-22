# Power Assist: Prepend To Array

Prepends a value to an array with Power Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/prepend-to-array/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Power Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/prepend-to-array/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "array[]": [
      {}
    ],
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/prepend-to-array/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "array[]": [{}],
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `array[]` | array<object> | yes | Array to prepend to. |
| `value` | string | yes | Value or array to prepend. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `valueType` | string | no | Optional type of the value. If blank, the value is treated as a string. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Result": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Result` | array<string> | Array with the new value prepended. |

## Native endpoint

Through the native Power Assist API, this operation is `POST /api/array/prepend` (base URL `https://power-assist.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/prepend-to-array.md) for the provider-specific parameters and requirements.

