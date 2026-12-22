# ClustDoc: List Templates By Background



```
POST https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-templates-by-background/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClustDoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-templates-by-background/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "background": "2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-templates-by-background/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "background": "2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `background` | string | yes | Template background identifier. Default: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "background": 1,
      "category": "string",
      "collect_phone": true,
      "color": "string",
      "created_at": "string",
      "deadline_type": "string",
      "id": 1,
      "is_live": true,
      "language": "string",
      "signature": "string",
      "team_id": 1,
      "title": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `background` | number |  |
| `category` | string |  |
| `collect_phone` | boolean |  |
| `color` | string |  |
| `created_at` | string |  |
| `deadline_type` | string |  |
| `id` | number |  |
| `is_live` | boolean |  |
| `language` | string |  |
| `signature` | string |  |
| `team_id` | number |  |
| `title` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native ClustDoc API, this operation is `GET /templates` (base URL `https://api.clustdoc.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates-by-background.md) for the provider-specific parameters and requirements.

