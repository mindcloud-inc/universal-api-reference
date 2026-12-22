# FileCloud: Update User

Replaces an existing user in FileCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/update-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FileCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/update-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "userName": "Ava Chen",
    "displayName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/update-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "userName": "Ava Chen",
      "displayName": "Ava Chen"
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
| `userName` | string | yes | User login name. |
| `displayName` | string | yes | Name that appears on the user interface. |
| `emails[]` | array<object> | no | Email objects, for example [{"value":"apps@mindcloud.co","type":"work","primary":true}]. |
| `active` | boolean | no | Whether the user is active. |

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

Through the native FileCloud API, this operation is `PUT /scim/Users/:id` (base URL `https://mindcloud.filecloudtrial.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user.md) for the provider-specific parameters and requirements.

