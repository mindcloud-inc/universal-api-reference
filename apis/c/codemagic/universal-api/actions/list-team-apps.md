# Codemagic: List Team Apps

Retrieves apps for a specific Codemagic team.

```
POST https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/list-team-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codemagic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/list-team-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/list-team-apps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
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
| `teamId` | string | yes | Codemagic team identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Optional app ID filter documented by Codemagic for team apps. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "icon_url": "https://example.com",
      "id": "string",
      "last_build_id": "string",
      "name": "Ava Chen",
      "project_type": "string",
      "repository": {},
      "settings_source": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `icon_url` | string |  |
| `id` | string |  |
| `last_build_id` | string |  |
| `name` | string |  |
| `project_type` | string |  |
| `repository` | object |  |
| `settings_source` | string |  |

## Native endpoint

Through the native Codemagic API, this operation is `GET /api/v3/teams/:team_id/apps` (base URL `https://codemagic.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-team-apps.md) for the provider-specific parameters and requirements.

