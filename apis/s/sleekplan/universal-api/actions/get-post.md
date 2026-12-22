# Sleekplan: Get Post



```
POST https://connect.mindcloud.co/v2/universal/apps/sleekplan/actions/get-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sleekplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sleekplan/actions/get-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sleekplan/actions/get-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `postId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canDelete": true,
      "canEdit": true,
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "feedbackId": 1,
      "productId": 1,
      "status": "string",
      "title": "string",
      "totalComments": 1,
      "totalDown": 1,
      "totalUp": 1,
      "type": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canDelete` | boolean |  |
| `canEdit` | boolean |  |
| `created` | date |  |
| `description` | string |  |
| `feedbackId` | number |  |
| `productId` | number |  |
| `status` | string |  |
| `title` | string |  |
| `totalComments` | number |  |
| `totalDown` | number |  |
| `totalUp` | number |  |
| `type` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Sleekplan API, this operation is `GET /post/:postid` (base URL `https://api.sleekplan.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post.md) for the provider-specific parameters and requirements.

