# Pumble: List Thread Replies

Retrieves replies for a Pumble thread message.

```
POST https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-thread-replies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pumble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-thread-replies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rootMessageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-thread-replies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rootMessageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channel` | string | no |  |
| `channelId` | string | no |  |
| `cursor` | string | no |  |
| `limit` | number | no |  |
| `rootMessageId` | string | yes |  |
| `strategy` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "channelId": "string",
      "deleted": true,
      "edited": true,
      "id": "string",
      "isFollowing": true,
      "subtype": "string",
      "text": "string",
      "threadReplyInfo": {
        "rootId": "string"
      },
      "timestamp": "string",
      "timestampMilli": 1,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `channelId` | string |  |
| `deleted` | boolean |  |
| `edited` | boolean |  |
| `id` | string |  |
| `isFollowing` | boolean |  |
| `subtype` | string |  |
| `text` | string |  |
| `threadReplyInfo.rootId` | string |  |
| `timestamp` | string |  |
| `timestampMilli` | number |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Pumble API, this operation is `GET /fetchThreadReplies` (base URL `https://pumble-api-keys.addons.marketplace.cake.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-thread-replies.md) for the provider-specific parameters and requirements.

