# Redbooth: Search

Finds matching records in your Redbooth account.

```
POST https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Redbooth `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `term` | string | yes | Search term |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "icon": "string",
      "parent_id": 1,
      "parent_type": "string",
      "tag_ids": [
        1
      ],
      "target_id": 1,
      "target_type": "string",
      "title": "string",
      "updated_at": 1,
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number |  |
| `icon` | string |  |
| `parent_id` | number |  |
| `parent_type` | string |  |
| `tag_ids` | array<number> |  |
| `target_id` | number |  |
| `target_type` | string |  |
| `title` | string |  |
| `updated_at` | number |  |
| `user_id` | number |  |

## Native endpoint

Through the native Redbooth API, this operation is `GET /search` (base URL `https://redbooth.com/api/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search.md) for the provider-specific parameters and requirements.

