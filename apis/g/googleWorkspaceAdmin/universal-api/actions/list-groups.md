# Google Workspace Admin: List Groups

Retrieves groups from Google Workspace Admin.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Workspace Admin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customer": "my_customer"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customer": "my_customer"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customer` | string | yes | Google customer identifier. Use my_customer for current tenant. Default: `my_customer`. |
| `domain` | string | no | Optional domain to limit listed groups to one domain. |
| `orderBy` | string | no | Field to sort groups by, for example email. |
| `pageToken` | string | no | Pagination token from a previous groups list response. |
| `query` | string | no | Search query for matching groups. |
| `sortOrder` | string | no | Sort direction for the results. |
| `userKey` | string | no | Only list groups that include this user as a member. |
| `maxResults` | number | no | Maximum number of users to return per page. Default: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "etag": "string",
      "groups": [
        {
          "adminCreated": true,
          "description": "string",
          "directMembersCount": "string",
          "email": "ava@example.com",
          "etag": "string",
          "id": "string",
          "kind": "string",
          "name": "Ava Chen",
          "nonEditableAliases": [
            "string"
          ]
        }
      ],
      "kind": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `etag` | string |  |
| `groups[].adminCreated` | boolean |  |
| `groups[].description` | string |  |
| `groups[].directMembersCount` | string |  |
| `groups[].email` | string |  |
| `groups[].etag` | string |  |
| `groups[].id` | string |  |
| `groups[].kind` | string |  |
| `groups[].name` | string |  |
| `groups[].nonEditableAliases[]` | string |  |
| `kind` | string |  |

## Native endpoint

Through the native Google Workspace Admin API, this operation is `GET /admin/directory/v1/groups` (base URL `https://admin.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

