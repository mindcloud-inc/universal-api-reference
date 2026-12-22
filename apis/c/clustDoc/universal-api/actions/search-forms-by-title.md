# ClustDoc: Search Forms By Title



```
POST https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-forms-by-title/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClustDoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-forms-by-title/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "test"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-forms-by-title/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "test"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Form title to match. Default: `test`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "absolute_path": "string",
      "created_at": "string",
      "form_data": {},
      "id": 1,
      "is_live": true,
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
| `absolute_path` | string |  |
| `created_at` | string |  |
| `form_data` | object |  |
| `id` | number |  |
| `is_live` | boolean |  |
| `team_id` | number |  |
| `title` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native ClustDoc API, this operation is `GET /forms` (base URL `https://api.clustdoc.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-forms-by-title.md) for the provider-specific parameters and requirements.

