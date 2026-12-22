# Pling: List Content Comments

Retrieves public content comments from Pling.

```
POST https://connect.mindcloud.co/v2/universal/apps/pling/actions/list-content-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pling `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pling/actions/list-content-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string",
    "contentId": "string",
    "contentId2": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pling/actions/list-content-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "string",
      "contentId": "string",
      "contentId2": "string"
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
| `type` | string | yes | OCS comment type. Use 1 for content comments. |
| `contentId` | string | yes | Pling content identifier whose comments should be listed. |
| `contentId2` | string | yes | Second OCS identifier segment; use 0 for top-level content comments. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | array<object> | Content comments returned by Pling. |

## Native endpoint

Through the native Pling API, this operation is `GET /comments/data/:type/:contentId/:contentId2` (base URL `https://api.pling.com/ocs/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-content-comments.md) for the provider-specific parameters and requirements.

