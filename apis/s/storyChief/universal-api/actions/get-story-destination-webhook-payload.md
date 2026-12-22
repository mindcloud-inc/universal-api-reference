# StoryChief: Get Story Destination Webhook Payload

Retrieves a story destination webhook payload from StoryChief.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyChief/actions/get-story-destination-webhook-payload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a StoryChief `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyChief/actions/get-story-destination-webhook-payload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "destinationId": 1,
    "storyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyChief/actions/get-story-destination-webhook-payload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "destinationId": 1,
      "storyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `destinationId` | number | yes | Destination identifier from the path. |
| `storyId` | number | yes | Story identifier from the path. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native StoryChief API returns.

## Native endpoint

Through the native StoryChief API, this operation is `GET /stories/:storyId/destinations/:destinationId/webhook` (base URL `https://api.storychief.io/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-story-destination-webhook-payload.md) for the provider-specific parameters and requirements.

