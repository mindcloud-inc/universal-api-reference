# Maildroppa Universal API Examples

These examples use the MindCloud API key and Maildroppa connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Count Subscribers

Counts Maildroppa subscribers by status.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/count-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/count-subscribers/run', {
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
      "formattedValue": "string",
      "value": 1
    }
  ],
  "meta": {}
}
```

See the full [Count Subscribers action reference](actions/count-subscribers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/maildroppa/latest/actions/count-subscribers).

## Add Subscriber Tag By Email



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/add-subscriber-tag-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/add-subscriber-tag-by-email/run', {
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
      "category": "string",
      "id": "string",
      "name": "Ava Chen",
      "systemTag": true,
      "userTag": true
    }
  ],
  "meta": {}
}
```

See the full [Add Subscriber Tag By Email action reference](actions/add-subscriber-tag-by-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/maildroppa/latest/actions/add-subscriber-tag-by-email).
