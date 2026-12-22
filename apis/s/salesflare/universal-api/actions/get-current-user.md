# Salesflare: Get Current User



```
POST https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesflare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/get-current-user/run', {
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
      "creationDate": "2026-05-07T12:00:00.000Z",
      "dataSources": [
        {}
      ],
      "disabled": true,
      "domain": "string",
      "email": "ava@example.com",
      "firstname": "Ava",
      "flags": [
        {}
      ],
      "id": 1,
      "intercomHash": "string",
      "isAdmin": true,
      "language": "string",
      "lastname": "Chen",
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "picture": "string",
      "role": {},
      "syncStatus": "string",
      "team": {},
      "trialExpired": true,
      "trialExpiryDate": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date | When the user record was created. |
| `dataSources` | array<object> | Connected data sources for the user account. |
| `disabled` | boolean | Whether the user account is disabled. |
| `domain` | string | The account domain associated with the user. |
| `email` | string | The user's primary email address. |
| `firstname` | string | The user's first name. |
| `flags` | array<object> | Feature flags and state for the user account. |
| `id` | number | The Salesflare user ID. |
| `intercomHash` | string | The Intercom hash associated with the user. |
| `isAdmin` | boolean | Whether the user is a Salesflare admin. |
| `language` | string | The user's language preference. |
| `lastname` | string | The user's last name. |
| `modificationDate` | date | When the user record was last modified. |
| `name` | string | The full display name. |
| `picture` | string | The avatar image URL. |
| `role` | object | The user's Salesflare role information. |
| `syncStatus` | string | The current sync state for the user account. |
| `team` | object | The Salesflare team details for the current user. |
| `trialExpired` | boolean | Whether the Salesflare trial has expired. |
| `trialExpiryDate` | date | When the Salesflare trial expires. |
| `type` | string | The Salesflare principal type. |

## Native endpoint

Through the native Salesflare API, this operation is `GET me` (base URL `https://api.salesflare.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

