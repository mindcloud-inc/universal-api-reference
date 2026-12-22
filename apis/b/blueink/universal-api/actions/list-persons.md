# Blueink: List Persons

Retrieves persons from your Blueink account.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueink/actions/list-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blueink `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueink/actions/list-persons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueink/actions/list-persons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Search by name, email, or phone. |
| `email` | string | no | Filter persons by email address. |
| `phone` | string | no | Filter persons by phone number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": [
        {
          "email": "ava@example.com",
          "id": "string",
          "kind": "string",
          "phone": "string"
        }
      ],
      "id": "string",
      "isUser": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channels[].email` | string |  |
| `channels[].id` | string |  |
| `channels[].kind` | string |  |
| `channels[].phone` | string |  |
| `id` | string |  |
| `isUser` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Blueink API, this operation is `GET /persons/` (base URL `https://api.blueink.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-persons.md) for the provider-specific parameters and requirements.

