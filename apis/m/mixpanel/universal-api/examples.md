# Mixpanel Universal API Examples

These examples use the MindCloud API key and Mixpanel connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Export Events

Retrieves raw events from Mixpanel.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/export-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "string",
    "toDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/export-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDate": "string",
      "toDate": "string"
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
      "response": "string"
    }
  ],
  "meta": {}
}
```

See the full [Export Events action reference](actions/export-events.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mixpanel/latest/actions/export-events).

## Append to Profile List Property

Appends values to a user profile list in Mixpanel.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/append-to-profile-list-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "distinctId": "user_123",
    "append": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/append-to-profile-list-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "distinctId": "user_123",
      "append": "[object Object]"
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
      "response": 1
    }
  ],
  "meta": {}
}
```

See the full [Append to Profile List Property action reference](actions/append-to-profile-list-property.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mixpanel/latest/actions/append-to-profile-list-property).
