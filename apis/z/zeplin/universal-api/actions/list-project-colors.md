# Zeplin: List Project Colors

Retrieves a list of project colors from Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-project-colors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-project-colors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-project-colors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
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
| `projectId` | string | yes | Project id |
| `includeLinkedStyleguides` | boolean | no | Whether to include linked styleguides or not |

## Response

```json
{
  "success": true,
  "data": [
    {
      "a": 1,
      "b": 1,
      "created": 1,
      "g": 1,
      "id": "string",
      "name": "Ava Chen",
      "r": 1,
      "source": {},
      "source_id": "string",
      "variable_info": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `a` | number |  |
| `b` | number |  |
| `created` | number |  |
| `g` | number |  |
| `id` | string |  |
| `name` | string |  |
| `r` | number |  |
| `source` | object |  |
| `source_id` | string |  |
| `variable_info` | object |  |

## Native endpoint

Through the native Zeplin API, this operation is `GET /projects/{project_id}/colors` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-colors.md) for the provider-specific parameters and requirements.

