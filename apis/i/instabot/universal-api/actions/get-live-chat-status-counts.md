# Instabot: Get Live Chat Status Counts

Retrieves live chat status counts from Instabot.

```
POST https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-live-chat-status-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instabot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-live-chat-status-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-live-chat-status-counts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchString` | string | no | Text used to filter chat status counts. |
| `startDate` | date | no | Start of the date window for live chat status counts. |
| `endDate` | date | no | End of the date window for live chat status counts. |
| `botDeletionStatus` | string | no | Filter counts by bot deletion status. Default: `all`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Instabot API returns.

## Native endpoint

Through the native Instabot API, this operation is `POST /instabot/chats/liveChatStatusCounts` (base URL `https://api.instabot.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-live-chat-status-counts.md) for the provider-specific parameters and requirements.

