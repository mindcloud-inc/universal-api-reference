# Apilio: Get Variable Condition



```
POST https://connect.mindcloud.co/v2/universal/apps/apilio/actions/get-variable-condition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apilio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apilio/actions/get-variable-condition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "a40f21df-7707-4898-9688-69bf1f8dd184"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apilio/actions/get-variable-condition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "a40f21df-7707-4898-9688-69bf1f8dd184"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | The UUID of the variable condition to retrieve. Default: `a40f21df-7707-4898-9688-69bf1f8dd184`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "evaluate": true,
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `evaluate` | boolean |  |
| `name` | string |  |
| `updatedAt` | date |  |
| `uuid` | string |  |

## Native endpoint

Through the native Apilio API, this operation is `GET /api/v1/variableconditions/{{uuid}}` (base URL `https://api.apilio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-variable-condition.md) for the provider-specific parameters and requirements.

