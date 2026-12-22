# Google Workspace Admin: List Group Members

Retrieves members from a Google Workspace Admin group.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-group-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Workspace Admin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-group-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-group-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupKey` | string | yes | Group email address, alias, or unique ID. |
| `includeDerivedMembership` | boolean | no | Include indirect memberships in the result. |
| `maxResults` | number | no | Maximum number of members to return (up to 200). |
| `pageToken` | string | no | Pagination token from a previous members list response. |
| `roles` | string | no | Filter members by role: OWNER, MANAGER, or MEMBER. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "etag": "string",
      "kind": "string",
      "members": [
        {
          "email": "ava@example.com",
          "etag": "string",
          "id": "string",
          "kind": "string",
          "role": "string",
          "status": "string",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `etag` | string |  |
| `kind` | string |  |
| `members[].email` | string |  |
| `members[].etag` | string |  |
| `members[].id` | string |  |
| `members[].kind` | string |  |
| `members[].role` | string |  |
| `members[].status` | string |  |
| `members[].type` | string |  |

## Native endpoint

Through the native Google Workspace Admin API, this operation is `GET /admin/directory/v1/groups/:groupKey/members` (base URL `https://admin.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-group-members.md) for the provider-specific parameters and requirements.

