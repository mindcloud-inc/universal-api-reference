# ntfy Universal API Examples

These examples use the MindCloud API key and ntfy connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Cached Topic Messages

Retrieves cached messages from an ntfy topic.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/list-cached-topic-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "topic": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/list-cached-topic-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "topic": "string"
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
      "actions": [
        {}
      ],
      "attachment": {},
      "click": "string",
      "event": "string",
      "expires": 1,
      "id": "string",
      "message": "string",
      "priority": 1,
      "sequence_id": "string",
      "tags": [
        "string"
      ],
      "time": 1,
      "title": "string",
      "topic": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Cached Topic Messages action reference](actions/list-cached-topic-messages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ntfy/latest/actions/list-cached-topic-messages).

## Publish Alertmanager Template Notification

Publishes an ntfy notification from the Alertmanager template.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/publish-alertmanager-template-notification/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/publish-alertmanager-template-notification/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "actions": [
        {}
      ],
      "attachment": {},
      "click": "string",
      "event": "string",
      "expires": 1,
      "id": "string",
      "message": "string",
      "priority": 1,
      "sequence_id": "string",
      "tags": [
        "string"
      ],
      "time": 1,
      "title": "string",
      "topic": "string"
    }
  ],
  "meta": {}
}
```

See the full [Publish Alertmanager Template Notification action reference](actions/publish-alertmanager-template-notification.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ntfy/latest/actions/publish-alertmanager-template-notification).
