# Postman: List Environments

Retrieves all accessible environments from Postman.

```
POST https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-environments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-environments/run', {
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
      "environments": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "isPublic": true,
          "name": "Ava Chen",
          "uid": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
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
| `environments[].createdAt` | date |  |
| `environments[].id` | string |  |
| `environments[].isPublic` | boolean |  |
| `environments[].name` | string |  |
| `environments[].uid` | string |  |
| `environments[].updatedAt` | date |  |

## Native endpoint

Through the native Postman API, this operation is `GET /environments` (base URL `https://api.getpostman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-environments.md) for the provider-specific parameters and requirements.

