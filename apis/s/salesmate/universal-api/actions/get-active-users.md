# Salesmate: Get Active Users



```
POST https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/get-active-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/get-active-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/get-active-users/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dateFormat": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "imagePath": "string",
      "isActive": 1,
      "isCurrentUser": true,
      "lastName": "Chen",
      "mobile": "string",
      "name": "Ava Chen",
      "photo": "string",
      "seats": [
        {}
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp. |
| `dateFormat` | string | Preferred date format. |
| `email` | string | User email address. |
| `firstName` | string | User first name. |
| `id` | number | Salesmate user ID. |
| `imagePath` | string | Image path. |
| `isActive` | number | Salesmate active flag. |
| `isCurrentUser` | boolean | Whether the user matches the connected account. |
| `lastName` | string | User last name. |
| `mobile` | string | User phone number. |
| `name` | string | Full user name. |
| `photo` | string | User photo URL or path. |
| `seats` | array<object> | Seat assignments. |
| `updatedAt` | date | Last update timestamp. |

## Native endpoint

Through the native Salesmate API, this operation is `GET /core/v4/users` (base URL `https://apis.salesmate.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-active-users.md) for the provider-specific parameters and requirements.

