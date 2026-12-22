# Convex: Get Project By Slug

Retrieves a project from Convex by slug.

```
POST https://connect.mindcloud.co/v2/universal/apps/convex/actions/get-project-by-slug/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Convex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convex/actions/get-project-by-slug/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamIdOrSlug": "string",
    "projectSlug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convex/actions/get-project-by-slug/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamIdOrSlug": "string",
      "projectSlug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamIdOrSlug` | string | yes | The Convex team ID or slug. |
| `projectSlug` | string | yes | The Convex project slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createTime": 1,
      "id": 1,
      "name": "Ava Chen",
      "slug": "string",
      "teamId": 1,
      "teamSlug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createTime` | number |  |
| `id` | number |  |
| `name` | string |  |
| `slug` | string |  |
| `teamId` | number |  |
| `teamSlug` | string |  |

## Native endpoint

Through the native Convex API, this operation is `GET /teams/:team_id_or_slug/projects/:project_slug` (base URL `https://api.convex.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-by-slug.md) for the provider-specific parameters and requirements.

