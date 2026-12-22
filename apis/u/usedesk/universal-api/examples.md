# Usedesk Universal API Examples

These examples use the MindCloud API key and Usedesk connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Channels

Retrieves a list of channels from Usedesk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-channels/run', {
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
      "channel_id": 1,
      "channel_name": "Ava Chen",
      "channel_type": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Channels action reference](actions/list-channels.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/usedesk/latest/actions/list-channels).

## Add Article Rating

Adds a rating to a knowledge base article in Usedesk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/add-article-rating/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "articleId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/add-article-rating/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "articleId": 1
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
      "rating": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Article Rating action reference](actions/add-article-rating.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/usedesk/latest/actions/add-article-rating).
