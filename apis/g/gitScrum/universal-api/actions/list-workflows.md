# GitScrum: List Workflows

Retrieves a list of GitScrum workflows.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/list-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitScrum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/list-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/list-workflows/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companySlug` | string | no |  |
| `projectSlug` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoarchive": 1,
      "clear_old_labels": true,
      "clear_old_users": true,
      "color": "string",
      "default": true,
      "description": "string",
      "emails": [
        "ava@example.com"
      ],
      "id": 1,
      "labels": [
        {}
      ],
      "position": 1,
      "slug": "string",
      "state": 1,
      "status": {},
      "tasks": {},
      "title": "string",
      "users": [
        {}
      ],
      "value_fixed": 1,
      "wip": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoarchive` | number |  |
| `clear_old_labels` | boolean |  |
| `clear_old_users` | boolean |  |
| `color` | string |  |
| `default` | boolean |  |
| `description` | string |  |
| `emails` | array<string> |  |
| `id` | number |  |
| `labels` | array<object> |  |
| `position` | number |  |
| `slug` | string |  |
| `state` | number |  |
| `status` | object |  |
| `tasks` | object |  |
| `title` | string |  |
| `users` | array<object> |  |
| `value_fixed` | number |  |
| `wip` | number |  |

## Native endpoint

Through the native GitScrum API, this operation is `GET /projects-workflows` (base URL `https://services.gitscrum.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflows.md) for the provider-specific parameters and requirements.

