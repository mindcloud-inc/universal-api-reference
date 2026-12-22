# RotaCloud: Get Leave Embargo

Retrieves a leave embargo from RotaCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-leave-embargo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-leave-embargo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-leave-embargo/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The leave embargo identifier to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end_am_pm": "string",
      "end_date": "string",
      "everyone": true,
      "id": 1,
      "message": "string",
      "start_am_pm": "string",
      "start_date": "string",
      "users": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end_am_pm` | string |  |
| `end_date` | string |  |
| `everyone` | boolean |  |
| `id` | number |  |
| `message` | string |  |
| `start_am_pm` | string |  |
| `start_date` | string |  |
| `users` | array<number> |  |

## Native endpoint

Through the native RotaCloud API, this operation is `GET /v1/leave_embargoes/:id` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-leave-embargo.md) for the provider-specific parameters and requirements.

