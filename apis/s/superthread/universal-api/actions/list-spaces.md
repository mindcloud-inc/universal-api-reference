# Superthread: List Spaces



```
POST https://connect.mindcloud.co/v2/universal/apps/superthread/actions/list-spaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Superthread `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superthread/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superthread/actions/list-spaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Workspace ID for the Superthread workspace. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "cursor": "string",
      "project_order": [
        "string"
      ],
      "projects": [
        {}
      ],
      "total_boards_count": 1,
      "total_projects_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `cursor` | string |  |
| `project_order` | array<string> |  |
| `projects` | array<object> |  |
| `total_boards_count` | number |  |
| `total_projects_count` | number |  |

## Native endpoint

Through the native Superthread API, this operation is `GET /:team_id/projects` (base URL `https://api.superthread.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-spaces.md) for the provider-specific parameters and requirements.

