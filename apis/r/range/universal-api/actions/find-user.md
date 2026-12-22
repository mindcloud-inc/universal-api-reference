# Range: Find User

Find a user by email or identity provider details.

```
POST https://connect.mindcloud.co/v2/universal/apps/range/actions/find-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Range `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/range/actions/find-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/range/actions/find-user/run', {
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
| `allowInactive` | boolean | no | Whether to include deactivated users. |
| `allowPending` | boolean | no | Whether to include pending users. |
| `email` | string | no | Plain text email address. |
| `emailHash` | string | no | Lowercase sha1 hash of the email. |
| `includeRefs` | boolean | no | Whether to include the user object. |
| `provider` | string | no | Linked identity provider name. |
| `providerId` | string | no | Provider-specific account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "user": {},
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `user` | object |  |
| `userId` | string |  |

## Native endpoint

Through the native Range API, this operation is `GET /v1/users/find` (base URL `https://api.range.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-user.md) for the provider-specific parameters and requirements.

