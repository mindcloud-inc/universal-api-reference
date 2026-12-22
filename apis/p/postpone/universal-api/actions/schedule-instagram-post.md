# Postpone: Schedule Instagram Post

Schedules an Instagram post in Postpone.

```
POST https://connect.mindcloud.co/v2/universal/apps/postpone/actions/schedule-instagram-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postpone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postpone/actions/schedule-instagram-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.input.username": "Ava Chen",
    "variables.input.mediaUrl": "https://example.com",
    "variables.input.submissions[].postAt": "string",
    "variables.input.submissions[].mediaType": "FEED_POST"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postpone/actions/schedule-instagram-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.input.username": "Ava Chen",
      "variables.input.mediaUrl": "https://example.com",
      "variables.input.submissions[].postAt": "string",
      "variables.input.submissions[].mediaType": "FEED_POST"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.input.username` | string | yes | The username of the connected Instagram account to post from. |
| `variables.input.caption` | string | no | The main caption for the Instagram post. |
| `variables.input.mediaUrl` | string | yes | URL of media to upload and attach to the post. |
| `variables.input.submissions[].postAt` | string | yes | When to publish the content in ISO 8601 format. |
| `variables.input.submissions[].mediaType` | string | yes | Type of Instagram content to schedule. Default: `FEED_POST`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "scheduleInstagramPost": {
        "errors": [
          {
            "field": "string",
            "message": "string"
          }
        ],
        "post": {
          "id": "string"
        },
        "success": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `scheduleInstagramPost.errors[].field` | string |  |
| `scheduleInstagramPost.errors[].message` | string |  |
| `scheduleInstagramPost.post.id` | string |  |
| `scheduleInstagramPost.success` | boolean |  |

## Native endpoint

Through the native Postpone API, this operation is `POST /gql` (base URL `https://api.postpone.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/schedule-instagram-post.md) for the provider-specific parameters and requirements.

