# GoCanvas: List Users



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-users/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `enabled` | boolean | no | Leave unset to return both enabled and disabled users. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "address2": "string",
      "city": "string",
      "country": "string",
      "createdAt": "string",
      "enabled": true,
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "login": "string",
      "phone": "string",
      "state": "string",
      "type": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `address2` | string |  |
| `city` | string |  |
| `country` | string |  |
| `createdAt` | string |  |
| `enabled` | boolean |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `login` | string |  |
| `phone` | string |  |
| `state` | string |  |
| `type` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native GoCanvas API, this operation is `GET /users` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

