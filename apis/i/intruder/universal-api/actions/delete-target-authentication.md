# Intruder: Delete Target Authentication



```
POST https://connect.mindcloud.co/v2/universal/apps/intruder/actions/delete-target-authentication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intruder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/delete-target-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targetId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intruder/actions/delete-target-authentication/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targetId": "string",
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
| `targetId` | string | yes | The Intruder target identifier. |
| `id` | string | yes | The Intruder target authentication identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "csrfTokenField": "string",
      "enabled": true,
      "id": 1,
      "isAjaxSpiderEnabled": true,
      "loggedInIndicator": "string",
      "loginFormUrl": "https://example.com",
      "loginUrl": "https://example.com",
      "logoutUrl": "https://example.com",
      "name": "Ava Chen",
      "passwordField": "string",
      "realm": "string",
      "recordedLoginFile": "string",
      "type": "string",
      "url": "https://example.com",
      "usernameField": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `csrfTokenField` | string |  |
| `enabled` | boolean |  |
| `id` | number |  |
| `isAjaxSpiderEnabled` | boolean |  |
| `loggedInIndicator` | string |  |
| `loginFormUrl` | string |  |
| `loginUrl` | string |  |
| `logoutUrl` | string |  |
| `name` | string |  |
| `passwordField` | string |  |
| `realm` | string |  |
| `recordedLoginFile` | string |  |
| `type` | string |  |
| `url` | string |  |
| `usernameField` | string |  |

## Native endpoint

Through the native Intruder API, this operation is `DELETE /targets/:target_id/authentications/:id/` (base URL `https://api.intruder.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-target-authentication.md) for the provider-specific parameters and requirements.

