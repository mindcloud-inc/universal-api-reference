# FileCloud: Get User by ID

Retrieves a user from FileCloud by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-user-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FileCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-user-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-user-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | User ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "displayName": "Ava Chen",
      "emails": [
        {}
      ],
      "groups": [
        {}
      ],
      "id": "string",
      "meta": {},
      "schemas": [
        "string"
      ],
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `displayName` | string |  |
| `emails` | array<object> |  |
| `groups` | array<object> |  |
| `id` | string |  |
| `meta` | object |  |
| `schemas` | array<string> |  |
| `userName` | string |  |

## Native endpoint

Through the native FileCloud API, this operation is `GET /scim/Users/:id` (base URL `https://mindcloud.filecloudtrial.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-by-id.md) for the provider-specific parameters and requirements.

