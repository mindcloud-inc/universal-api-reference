# Formatting: Add/Subtract Time

Adds or subtracts time in the Formatting app.

```
POST https://connect.mindcloud.co/v2/universal/apps/formatting/actions/add-subtract-time/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formatting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formatting/actions/add-subtract-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "string",
    "operationMode": "string",
    "duration": 1,
    "unit": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formatting/actions/add-subtract-time/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "string",
      "operationMode": "string",
      "duration": 1,
      "unit": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | The starting date or time value. |
| `operationMode` | string | yes | Whether to add or subtract time. |
| `duration` | number | yes | The amount of time to add or subtract. |
| `unit` | string | yes | The time unit to apply. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateTime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateTime` | string |  |

## Native endpoint

Through the native Formatting API, this operation is `POST /post` (base URL `https://postman-echo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-subtract-time.md) for the provider-specific parameters and requirements.

