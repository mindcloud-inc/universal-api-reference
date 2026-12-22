# DialMyCalls: Get Caller ID

Retrieves a caller ID from DialMyCalls.

```
POST https://connect.mindcloud.co/v2/universal/apps/dialMyCalls/actions/get-caller-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DialMyCalls `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dialMyCalls/actions/get-caller-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calleridId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dialMyCalls/actions/get-caller-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "calleridId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `calleridId` | string | yes | The DialMyCalls caller ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approved": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "phone": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approved` | boolean |  |
| `createdAt` | date |  |
| `id` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native DialMyCalls API, this operation is `GET /callerid/:CalleridId` (base URL `https://{{credentials.apiKey}}@api.dialmycalls.com/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-caller-id.md) for the provider-specific parameters and requirements.

