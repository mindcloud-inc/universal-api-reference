# SignWell: Get Credentials

Retrieves account and user details from SignWell.

```
POST https://connect.mindcloud.co/v2/universal/apps/signWell/actions/get-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignWell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signWell/actions/get-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signWell/actions/get-credentials/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {
        "activeTemplates": 1,
        "activeUsers": [
          {
            "email": "ava@example.com",
            "hasGoogleRegistration": true,
            "id": "string",
            "name": "Ava Chen"
          }
        ],
        "canCreateCompletionDocument": true,
        "canCreateTemplate": true,
        "canCreateTrackingDocument": true,
        "id": "string",
        "name": "Ava Chen",
        "planTier": "string"
      },
      "archived": true,
      "contact": {
        "altPhoneNumber": {},
        "archived": true,
        "companyName": {},
        "email": "ava@example.com",
        "id": "string",
        "initials": "string",
        "name": "Ava Chen",
        "phoneNumber": {},
        "website": {}
      },
      "id": "string",
      "role": "string",
      "user": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "hasGoogleRegistration": true,
        "id": "string",
        "name": "Ava Chen"
      },
      "workspace": {
        "activeTemplates": 1,
        "activeUsers": [
          {
            "email": "ava@example.com",
            "hasGoogleRegistration": true,
            "id": "string",
            "name": "Ava Chen"
          }
        ],
        "canCreateCompletionDocument": true,
        "canCreateTemplate": true,
        "canCreateTrackingDocument": true,
        "id": "string",
        "name": "Ava Chen",
        "planTier": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account.activeTemplates` | number |  |
| `account.activeUsers[].email` | string |  |
| `account.activeUsers[].hasGoogleRegistration` | boolean |  |
| `account.activeUsers[].id` | string |  |
| `account.activeUsers[].name` | string |  |
| `account.canCreateCompletionDocument` | boolean |  |
| `account.canCreateTemplate` | boolean |  |
| `account.canCreateTrackingDocument` | boolean |  |
| `account.id` | string |  |
| `account.name` | string |  |
| `account.planTier` | string |  |
| `archived` | boolean |  |
| `contact.altPhoneNumber` | object |  |
| `contact.archived` | boolean |  |
| `contact.companyName` | object |  |
| `contact.email` | string |  |
| `contact.id` | string |  |
| `contact.initials` | string |  |
| `contact.name` | string |  |
| `contact.phoneNumber` | object |  |
| `contact.website` | object |  |
| `id` | string |  |
| `role` | string |  |
| `user.email` | string |  |
| `user.firstName` | string |  |
| `user.hasGoogleRegistration` | boolean |  |
| `user.id` | string |  |
| `user.name` | string |  |
| `workspace.activeTemplates` | number |  |
| `workspace.activeUsers[].email` | string |  |
| `workspace.activeUsers[].hasGoogleRegistration` | boolean |  |
| `workspace.activeUsers[].id` | string |  |
| `workspace.activeUsers[].name` | string |  |
| `workspace.canCreateCompletionDocument` | boolean |  |
| `workspace.canCreateTemplate` | boolean |  |
| `workspace.canCreateTrackingDocument` | boolean |  |
| `workspace.id` | string |  |
| `workspace.name` | string |  |
| `workspace.planTier` | string |  |

## Native endpoint

Through the native SignWell API, this operation is `GET /me` (base URL `https://www.signwell.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credentials.md) for the provider-specific parameters and requirements.

