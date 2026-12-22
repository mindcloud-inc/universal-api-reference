# Vimeo: List Projects

Retrieves a user's projects from Vimeo.

```
POST https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vimeo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "152184"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "152184"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | The ID of the user. Example: `152184`. |
| `query` | string | no | The search query to use to filter the results. Example: `Stop motion`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sort` | list<string> | no | The way to sort the results. One of: `date`, `default`, `modified_time`, `name`, `pinned_on`. Example: `date`. |
| `direction` | list<string> | no | The sort direction of the results. One of: `asc`, `desc`. Example: `asc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessGrant": {},
      "createdTime": "2026-05-07T12:00:00.000Z",
      "isPinned": true,
      "isPrivateToUser": true,
      "lastUserActionEventDate": "2026-05-07T12:00:00.000Z",
      "link": "https://example.com",
      "manageLink": "https://example.com",
      "metadata": {},
      "modifiedTime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "pinnedOn": "2026-05-07T12:00:00.000Z",
      "privacy": {},
      "resourceKey": "string",
      "uri": "string",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessGrant` | object | The access grant for the project, when present. |
| `createdTime` | date | When the project was created. |
| `isPinned` | boolean | Whether the project is pinned. |
| `isPrivateToUser` | boolean | Whether the project is private to the user. |
| `lastUserActionEventDate` | date | When the last user action occurred in the project. |
| `link` | string | The public project link when Vimeo provides one. |
| `manageLink` | string | The Vimeo manage URL for the project. |
| `metadata` | object | The project metadata connections and interactions. |
| `modifiedTime` | date | When the project was last modified. |
| `name` | string | The project name. |
| `pinnedOn` | date | When the project was pinned, when present. |
| `privacy` | object | The project privacy settings. |
| `resourceKey` | string | The Vimeo resource key for the project. |
| `uri` | string | The project URI. |
| `user` | object | The project owner. |

## Native endpoint

Through the native Vimeo API, this operation is `GET /users/:user_id/projects` (base URL `https://api.vimeo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

