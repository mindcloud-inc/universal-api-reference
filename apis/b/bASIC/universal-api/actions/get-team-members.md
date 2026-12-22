# BASIC: Get team members

Retrieves team members from BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-team-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-team-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-team-members/run', {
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
          "account_id": "string",
          "created_at": "2026-05-07T12:00:00.000Z",
          "role_name": "Ava Chen",
          "roles": "string"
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
| `data[].account_id` | string |  |
| `data[].created_at` | date |  |
| `data[].role_name` | string |  |
| `data[].roles` | string |  |

## Native endpoint

Through the native BASIC API, this operation is `GET /team/{team_id}/member` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-members.md) for the provider-specific parameters and requirements.

