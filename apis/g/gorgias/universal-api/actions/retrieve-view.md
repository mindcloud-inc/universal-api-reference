# Gorgias: Retrieve View

Retrieves a view from Gorgias.

```
POST https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-view/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gorgias `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-view/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-view/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | View ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "created_datetime": "string",
      "deactivated_datetime": "string",
      "decoration": {},
      "fields": [
        {}
      ],
      "filters": [
        {}
      ],
      "filters_ast": {},
      "id": 1,
      "name": "Ava Chen",
      "order_by": "string",
      "order_dir": "string",
      "search": "string",
      "section_id": 1,
      "shared_with_teams": [
        {}
      ],
      "shared_with_users": [
        {}
      ],
      "slug": "string",
      "type": "string",
      "uri": "string",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `created_datetime` | string |  |
| `deactivated_datetime` | string |  |
| `decoration` | object |  |
| `fields` | array<object> |  |
| `filters` | array<object> |  |
| `filters_ast` | object |  |
| `id` | number |  |
| `name` | string |  |
| `order_by` | string |  |
| `order_dir` | string |  |
| `search` | string |  |
| `section_id` | number |  |
| `shared_with_teams` | array<object> |  |
| `shared_with_users` | array<object> |  |
| `slug` | string |  |
| `type` | string |  |
| `uri` | string |  |
| `visibility` | string |  |

## Native endpoint

Through the native Gorgias API, this operation is `GET /views/:id` (base URL `https://{{credentials.subdomain}}.gorgias.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-view.md) for the provider-specific parameters and requirements.

