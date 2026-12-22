# GoDial: Get User

Retrieves details for a user from GoDial.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDial/actions/accounts-view/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDial `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDial/actions/accounts-view/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDial/actions/accounts-view/run', {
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
| `id` | string | yes | Account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyId": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "forcePasswordReset": true,
      "id": "string",
      "isEmailVerified": true,
      "lists": [
        {}
      ],
      "name": "Ava Chen",
      "permissions": {},
      "phone": "string",
      "role": "string",
      "teams": [
        {}
      ],
      "teamsId": [
        "string"
      ],
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyId` | string |  |
| `createdOn` | date |  |
| `email` | string |  |
| `forcePasswordReset` | boolean |  |
| `id` | string |  |
| `isEmailVerified` | boolean |  |
| `lists` | array<object> |  |
| `name` | string |  |
| `permissions` | object |  |
| `phone` | string |  |
| `role` | string |  |
| `teams` | array<object> |  |
| `teamsId` | array<string> |  |
| `username` | string |  |

## Native endpoint

Through the native GoDial API, this operation is `GET /externals/accounts/[:id]/view` (base URL `https://enterprise.godial.cc/meta/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/accounts-view.md) for the provider-specific parameters and requirements.

