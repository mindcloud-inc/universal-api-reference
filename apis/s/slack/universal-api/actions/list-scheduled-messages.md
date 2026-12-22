# Slack: List Scheduled Messages

Retrieves scheduled messages from a Slack workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-scheduled-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Slack `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-scheduled-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-scheduled-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `channel` | list | no | Channel to send the message to. |
| `latest` | date | no | A Unix timestamp of the latest value in the time range |
| `oldest` | date | no | A Unix timestamp of the oldest value in the time range |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelId": "string",
      "dateCreated": 1,
      "id": "string",
      "postAt": 1,
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelId` | string |  |
| `dateCreated` | number |  |
| `id` | string |  |
| `postAt` | number |  |
| `text` | string |  |

## Native endpoint

Through the native Slack API, this operation is `POST chat.scheduledMessages.list` (base URL `https://slack.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-scheduled-messages.md) for the provider-specific parameters and requirements.

