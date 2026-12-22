# Good Grants: List users

Retrieves users from Good Grants.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Good Grants `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-users/run', {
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
| `page` | number | no | Page number greater than 0. |
| `perPage` | number | no | Results per page, between 1 and 100. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "analyticsCookies": true,
      "broadcastEmails": true,
      "comments": "string",
      "confirmation": "string",
      "confirmedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "language": {},
      "lastName": "Chen",
      "marketingCookies": true,
      "mobile": "string",
      "name": "Ava Chen",
      "necessaryCookies": true,
      "notificationEmails": true,
      "notificationSms": true,
      "roles": [
        {}
      ],
      "slug": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `analyticsCookies` | boolean |  |
| `broadcastEmails` | boolean |  |
| `comments` | string |  |
| `confirmation` | string |  |
| `confirmedAt` | date |  |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `language` | object |  |
| `lastName` | string |  |
| `marketingCookies` | boolean |  |
| `mobile` | string |  |
| `name` | string |  |
| `necessaryCookies` | boolean |  |
| `notificationEmails` | boolean |  |
| `notificationSms` | boolean |  |
| `roles` | array<object> |  |
| `slug` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Good Grants API, this operation is `GET user` (base URL `https://api.cr4ce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

