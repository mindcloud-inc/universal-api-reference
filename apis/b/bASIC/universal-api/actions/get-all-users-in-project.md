# BASIC: Get all users in project

Retrieves project users from BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-all-users-in-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-all-users-in-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-all-users-in-project/run', {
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
      "data": [
        {
          "created_at": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "last_seen_at": "2026-05-07T12:00:00.000Z",
          "meta": {},
          "pds_url": "https://example.com",
          "profile": {},
          "status": "string",
          "user_did": "string"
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
| `data[].created_at` | date |  |
| `data[].id` | string |  |
| `data[].last_seen_at` | date |  |
| `data[].meta` | object |  |
| `data[].pds_url` | string |  |
| `data[].profile` | object |  |
| `data[].status` | string |  |
| `data[].user_did` | string |  |

## Native endpoint

Through the native BASIC API, this operation is `GET /project/{id}/user/` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-users-in-project.md) for the provider-specific parameters and requirements.

