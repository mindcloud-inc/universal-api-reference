# Slack: List Message Replies

Retrieves replies from a Slack conversation thread.

```
POST https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-message-replies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Slack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-message-replies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channel": "string",
    "ts": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-message-replies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channel": "string",
      "ts": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channel` | list<string> | yes | Conversation ID to fetch thread from. |
| `ts` | list<string> | yes | Unique identifier of either a thread’s parent message or a message in the thread. ts must be the timestamp of an existing message with 0 or more replies. If there are no replies then just the single message referenced by ts will return - it is just an ordinary, unthreaded message. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeAllMetadata` | boolean<string> | no | Return all metadata associated with this message. |
| `inclusive` | boolean | no | Include messages with oldest or latest timestamps in results. Ignored unless either timestamp is specified. |
| `latest` | date | no | Only messages before this Unix timestamp will be included in results. |
| `oldest` | date | no | Only messages after this Unix timestamp will be included in results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blocks": [
        {
          "blockId": "string",
          "elements": [
            {
              "elements": [
                {
                  "text": "string",
                  "type": "string"
                }
              ],
              "type": "string"
            }
          ],
          "type": "string"
        }
      ],
      "clientMsgId": "string",
      "edited": {
        "ts": "string",
        "user": "string"
      },
      "isLocked": true,
      "lastRead": "string",
      "latestReply": "string",
      "reactions": [
        {
          "count": 1,
          "name": "Ava Chen",
          "users": [
            "string"
          ]
        }
      ],
      "replyCount": 1,
      "replyUsers": [
        "string"
      ],
      "replyUsersCount": 1,
      "subscribed": true,
      "team": "string",
      "text": "string",
      "threadTs": "string",
      "ts": "string",
      "type": "string",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blocks[].blockId` | string |  |
| `blocks[].elements[].elements[].text` | string |  |
| `blocks[].elements[].elements[].type` | string |  |
| `blocks[].elements[].type` | string |  |
| `blocks[].type` | string |  |
| `clientMsgId` | string |  |
| `edited.ts` | string |  |
| `edited.user` | string |  |
| `isLocked` | boolean |  |
| `lastRead` | string |  |
| `latestReply` | string |  |
| `reactions[].count` | number |  |
| `reactions[].name` | string |  |
| `reactions[].users[]` | string |  |
| `replyCount` | number |  |
| `replyUsers[]` | string |  |
| `replyUsersCount` | number |  |
| `subscribed` | boolean |  |
| `team` | string |  |
| `text` | string |  |
| `threadTs` | string |  |
| `ts` | string |  |
| `type` | string |  |
| `user` | string |  |

## Native endpoint

Through the native Slack API, this operation is `GET conversations.replies` (base URL `https://slack.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-message-replies.md) for the provider-specific parameters and requirements.

