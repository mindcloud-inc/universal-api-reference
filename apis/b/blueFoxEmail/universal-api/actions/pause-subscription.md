# BlueFox Email: Pause Subscription

Pauses a subscriber in a BlueFox Email list.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/pause-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlueFox Email `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/pause-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriberListId": "string",
    "subscriberEmailAddress": "ava@example.com",
    "pausedUntil": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/pause-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriberListId": "string",
      "subscriberEmailAddress": "ava@example.com",
      "pausedUntil": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriberListId` | string | yes | BlueFox subscriber list ID. |
| `subscriberEmailAddress` | string | yes | Email address of the subscriber to pause. |
| `pausedUntil` | string | yes | ISO date string for how long the subscriber stays paused. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "__v": 1,
      "_id": "string",
      "accountId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "lastReceiveDate": "2026-05-07T12:00:00.000Z",
      "pausedUntil": "2026-05-07T12:00:00.000Z",
      "projectId": "string",
      "status": "string",
      "subscriberListId": "string",
      "tags": [
        "string"
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__v` | number |  |
| `_id` | string |  |
| `accountId` | string |  |
| `createdAt` | date |  |
| `email` | string |  |
| `lastReceiveDate` | date |  |
| `pausedUntil` | date |  |
| `projectId` | string |  |
| `status` | string |  |
| `subscriberListId` | string |  |
| `tags` | array<string> |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native BlueFox Email API, this operation is `PATCH /v1/subscriber-lists/:subscriberListId/:subscriberEmailAddress` (base URL `https://api.bluefox.email`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/pause-subscription.md) for the provider-specific parameters and requirements.

