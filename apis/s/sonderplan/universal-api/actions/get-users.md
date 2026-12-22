# Sonderplan: Get Users



```
POST https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sonderplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-users/run', {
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
      "firstName": "Ava",
      "groupId": 1,
      "id": 1,
      "lastName": "Chen",
      "locale": "string",
      "primaryEmail": "ava@example.com",
      "timezone": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string |  |
| `groupId` | number |  |
| `id` | number |  |
| `lastName` | string |  |
| `locale` | string |  |
| `primaryEmail` | string |  |
| `timezone` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Sonderplan API, this operation is `GET /user` (base URL `https://api.sonderplan.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-users.md) for the provider-specific parameters and requirements.

