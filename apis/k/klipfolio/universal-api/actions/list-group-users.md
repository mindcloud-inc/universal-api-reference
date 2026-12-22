# Klipfolio: List Group Users

Retrieves users assigned to a Klipfolio group.

```
POST https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/list-group-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Klipfolio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/list-group-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/list-group-users/run', {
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
| `groupId` | string | no | The Klipfolio group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "date_created": "string",
      "date_last_login": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "is_locked_out": true,
      "last_name": "Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string |  |
| `date_created` | string |  |
| `date_last_login` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `is_locked_out` | boolean |  |
| `last_name` | string |  |

## Native endpoint

Through the native Klipfolio API, this operation is `GET /groups/:groupId/users` (base URL `https://app.klipfolio.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-group-users.md) for the provider-specific parameters and requirements.

