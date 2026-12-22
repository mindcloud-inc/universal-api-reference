# RotaCloud: Create Leave Entry

Creates a leave record in RotaCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/create-leave-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/create-leave-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "users[]": [
      1
    ],
    "type": 1,
    "start_date": "string",
    "end_date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/create-leave-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "users[]": [1],
      "type": 1,
      "start_date": "string",
      "end_date": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `users[]` | array<number> | yes | User IDs receiving the leave entry. |
| `user` | number | no | Primary user for leave creation headers. |
| `type` | number | yes | Leave type ID. |
| `start_date` | string | yes | Leave entry start date in YYYY-MM-DD format. |
| `end_date` | string | yes | Leave entry end date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "admin": 1,
      "admin_message": "string",
      "dates": [
        {}
      ],
      "deleted": true,
      "end_date": "string",
      "hours": {},
      "id": 1,
      "paid": true,
      "replied_at": 1,
      "requested": true,
      "requested_at": 1,
      "start_date": "string",
      "status": "string",
      "type": 1,
      "user": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin` | number |  |
| `admin_message` | string |  |
| `dates` | array<object> |  |
| `deleted` | boolean |  |
| `end_date` | string |  |
| `hours` | object |  |
| `id` | number |  |
| `paid` | boolean |  |
| `replied_at` | number |  |
| `requested` | boolean |  |
| `requested_at` | number |  |
| `start_date` | string |  |
| `status` | string |  |
| `type` | number |  |
| `user` | number |  |

## Native endpoint

Through the native RotaCloud API, this operation is `POST /v1/leave` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-leave-entry.md) for the provider-specific parameters and requirements.

