# BlueFox Email Universal API Examples

These examples use the MindCloud API key and BlueFox Email connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Subscribers

Retrieves subscribers from a BlueFox Email list.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriberListId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/list-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriberListId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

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

See the full [List Subscribers action reference](actions/list-subscribers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blueFoxEmail/latest/actions/list-subscribers).

## Activate Subscription

Activates a subscriber in a BlueFox Email list.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/activate-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriberListId": "string",
    "subscriberEmailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/activate-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriberListId": "string",
      "subscriberEmailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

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

See the full [Activate Subscription action reference](actions/activate-subscription.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blueFoxEmail/latest/actions/activate-subscription).
