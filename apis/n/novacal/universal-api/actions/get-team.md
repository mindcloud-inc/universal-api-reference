# Novacal: Get Team

Retrieves team details from Novacal.

```
POST https://connect.mindcloud.co/v2/universal/apps/novacal/actions/get-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novacal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novacal/actions/get-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novacal/actions/get-team/run', {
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
      "about": "string",
      "id": 1,
      "logo": "string",
      "name": "Ava Chen",
      "username": "Ava Chen",
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `about` | string | Team description. |
| `id` | number | Team ID. |
| `logo` | string | Team logo URL. |
| `name` | string | Team name. |
| `username` | string | Team username. |
| `users` | array<object> | Team members. |

## Native endpoint

Through the native Novacal API, this operation is `GET /v1/teams/:id` (base URL `https://api.novacal.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team.md) for the provider-specific parameters and requirements.

