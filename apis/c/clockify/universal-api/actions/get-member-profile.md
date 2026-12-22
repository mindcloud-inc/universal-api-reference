# Clockify: Get Member Profile

Retrieves a member profile from Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-member-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-member-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-member-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes |  |
| `userId` | string<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "hasPassword": true,
      "hasPendingApprovalRequest": true,
      "imageUrl": "https://example.com",
      "name": "Ava Chen",
      "userCustomFieldValues": [
        [
          "string"
        ]
      ],
      "weekStart": "string",
      "workCapacity": "string",
      "workingDays": [
        [
          "string"
        ]
      ],
      "workspaceNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `hasPassword` | boolean |  |
| `hasPendingApprovalRequest` | boolean |  |
| `imageUrl` | string |  |
| `name` | string |  |
| `userCustomFieldValues[]` | array |  |
| `weekStart` | string |  |
| `workCapacity` | string |  |
| `workingDays[]` | array<string> |  |
| `workspaceNumber` | number |  |

## Native endpoint

Through the native Clockify API, this operation is `GET workspaces/:workspaceId/member-profile/:userId` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member-profile.md) for the provider-specific parameters and requirements.

