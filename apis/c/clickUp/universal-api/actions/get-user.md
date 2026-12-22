# ClickUp: Get User

Retrieves details for a ClickUp Workspace user.

```
POST https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamID": "string",
    "userID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamID": "string",
      "userID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeShared` | boolean | no |  |
| `teamID` | list | yes |  |
| `userID` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "member": {
        "invitedBy": {
          "color": "string",
          "email": "ava@example.com",
          "id": 1,
          "initials": "string",
          "profilePicture": "string",
          "username": "Ava Chen"
        },
        "shared": {
          "folders": [
            "string"
          ],
          "lists": [
            "string"
          ],
          "tasks": [
            "string"
          ]
        },
        "user": {
          "color": "string",
          "customRole": {
            "id": 1,
            "name": "Ava Chen"
          },
          "dateInvited": "string",
          "dateJoined": "string",
          "email": "ava@example.com",
          "id": 1,
          "initials": "string",
          "lastActive": "string",
          "profilePicture": "string",
          "role": 1,
          "username": "Ava Chen"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `member` | object |  |
| `member.invitedBy` | object |  |
| `member.invitedBy.color` | string |  |
| `member.invitedBy.email` | string |  |
| `member.invitedBy.id` | number |  |
| `member.invitedBy.initials` | string |  |
| `member.invitedBy.profilePicture` | string |  |
| `member.invitedBy.username` | string |  |
| `member.shared` | object |  |
| `member.shared.folders` | array |  |
| `member.shared.folders[]` | string |  |
| `member.shared.lists` | array |  |
| `member.shared.lists[]` | string |  |
| `member.shared.tasks` | array |  |
| `member.shared.tasks[]` | string |  |
| `member.user` | object |  |
| `member.user.color` | string |  |
| `member.user.customRole` | object |  |
| `member.user.customRole.id` | number |  |
| `member.user.customRole.name` | string |  |
| `member.user.dateInvited` | string |  |
| `member.user.dateJoined` | string |  |
| `member.user.email` | string |  |
| `member.user.id` | number |  |
| `member.user.initials` | string |  |
| `member.user.lastActive` | string |  |
| `member.user.profilePicture` | string |  |
| `member.user.role` | number |  |
| `member.user.username` | string |  |

## Native endpoint

Through the native ClickUp API, this operation is `GET team/:team_id/user/:user_id` (base URL `https://api.clickup.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

