# Slack: List Message Reactions

Retrieves reactions for an item in Slack.

```
POST https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-message-reactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Slack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-message-reactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channel": "string",
    "timestamp": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-message-reactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channel": "string",
      "timestamp": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channel` | list<string> | yes | Channel where the message to get reactions for was posted. |
| `timestamp` | list<string> | yes | Timestamp of the message to get reactions for. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `full` | boolean | no | If true always return the complete reaction list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "message": {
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
        "permalink": "https://example.com",
        "reactions": [
          {
            "count": 1,
            "name": "Ava Chen",
            "users": [
              "string"
            ]
          }
        ],
        "team": "string",
        "text": "string",
        "ts": "string",
        "type": "string",
        "user": "string"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | string |  |
| `message.blocks[].blockId` | string |  |
| `message.blocks[].elements[].elements[].text` | string |  |
| `message.blocks[].elements[].elements[].type` | string |  |
| `message.blocks[].elements[].type` | string |  |
| `message.blocks[].type` | string |  |
| `message.clientMsgId` | string |  |
| `message.edited.ts` | string |  |
| `message.edited.user` | string |  |
| `message.permalink` | string |  |
| `message.reactions[].count` | number |  |
| `message.reactions[].name` | string |  |
| `message.reactions[].users[]` | string |  |
| `message.team` | string |  |
| `message.text` | string |  |
| `message.ts` | string |  |
| `message.type` | string |  |
| `message.user` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Slack API, this operation is `GET reactions.get` (base URL `https://slack.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-message-reactions.md) for the provider-specific parameters and requirements.

