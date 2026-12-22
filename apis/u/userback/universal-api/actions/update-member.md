# Userback: Update Member

Updates a Userback member.

```
POST https://connect.mindcloud.co/v2/universal/apps/userback/actions/update-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Userback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userback/actions/update-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "70543",
    "name": "App Account"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userback/actions/update-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "70543",
      "name": "App Account"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The member ID to update. Example: `70543`. |
| `name` | string | yes | The updated member name. Example: `App Account`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": 1,
      "isDisabled": true,
      "name": "Ava Chen",
      "role": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `id` | number |  |
| `isDisabled` | boolean |  |
| `name` | string |  |
| `role` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Userback API, this operation is `PATCH /member/:id` (base URL `https://rest.userback.io/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-member.md) for the provider-specific parameters and requirements.

