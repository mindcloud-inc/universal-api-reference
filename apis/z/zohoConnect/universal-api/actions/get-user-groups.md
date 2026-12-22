# Zoho Connect: Get User Groups

Retrieves a user's groups from Zoho Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-user-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-user-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scopeId": "string",
    "isRecentSort": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-user-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scopeId": "string",
      "isRecentSort": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scopeId` | string | yes | Network ID. |
| `isRecentSort` | boolean | yes | Sort groups by recency. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessType": "string",
      "adminUsersDetails": [
        {
          "canFollow": "string",
          "id": "string",
          "name": "Ava Chen",
          "zuid": "string"
        }
      ],
      "bgColor": "string",
      "canDelete": "string",
      "canJoin": "string",
      "clientSharedInfo": {
        "img": "string",
        "msg": "string"
      },
      "desc": "string",
      "id": "string",
      "isAdmin": "string",
      "isClosed": "string",
      "isFavourite": "string",
      "isJoined": "string",
      "isPrivate": "string",
      "isUserFollow": "string",
      "logo": "string",
      "logoUrl": "https://example.com",
      "name": "Ava Chen",
      "partitionUrl": "https://example.com",
      "role": "string",
      "status": "string",
      "subType": "string",
      "time": "string",
      "type": "string",
      "typeOrd": "string",
      "url": "https://example.com",
      "userDetails": {
        "canFollow": "string",
        "id": "string",
        "name": "Ava Chen",
        "zuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessType` | string |  |
| `adminUsersDetails[].canFollow` | string |  |
| `adminUsersDetails[].id` | string |  |
| `adminUsersDetails[].name` | string |  |
| `adminUsersDetails[].zuid` | string |  |
| `bgColor` | string |  |
| `canDelete` | string |  |
| `canJoin` | string |  |
| `clientSharedInfo.img` | string |  |
| `clientSharedInfo.msg` | string |  |
| `desc` | string |  |
| `id` | string |  |
| `isAdmin` | string |  |
| `isClosed` | string |  |
| `isFavourite` | string |  |
| `isJoined` | string |  |
| `isPrivate` | string |  |
| `isUserFollow` | string |  |
| `logo` | string |  |
| `logoUrl` | string |  |
| `name` | string |  |
| `partitionUrl` | string |  |
| `role` | string |  |
| `status` | string |  |
| `subType` | string |  |
| `time` | string |  |
| `type` | string |  |
| `typeOrd` | string |  |
| `url` | string |  |
| `userDetails.canFollow` | string |  |
| `userDetails.id` | string |  |
| `userDetails.name` | string |  |
| `userDetails.zuid` | string |  |

## Native endpoint

Through the native Zoho Connect API, this operation is `GET /pulse/api/userGroups` (base URL `https://connect.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-groups.md) for the provider-specific parameters and requirements.

