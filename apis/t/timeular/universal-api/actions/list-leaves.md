# Timeular: List Leaves

Retrieves leave requests from your Timeular workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/list-leaves/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/list-leaves/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/list-leaves/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "timeLeaves": [
        {
          "endDate": "string",
          "id": "string",
          "note": "string",
          "startDate": "string",
          "status": "string",
          "typeId": "string",
          "user": {
            "email": "ava@example.com",
            "id": "string",
            "name": "Ava Chen"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `timeLeaves[].endDate` | string |  |
| `timeLeaves[].id` | string |  |
| `timeLeaves[].note` | string |  |
| `timeLeaves[].startDate` | string |  |
| `timeLeaves[].status` | string |  |
| `timeLeaves[].typeId` | string |  |
| `timeLeaves[].user.email` | string |  |
| `timeLeaves[].user.id` | string |  |
| `timeLeaves[].user.name` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `GET /api/v4/leaves` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-leaves.md) for the provider-specific parameters and requirements.

