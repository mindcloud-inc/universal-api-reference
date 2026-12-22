# Pushover Universal API Examples

These examples use the MindCloud API key and Pushover connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate User or Group



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushover/actions/validate-user-or-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushover/actions/validate-user-or-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "user": "string"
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
      "devices": [
        "string"
      ],
      "group": 1,
      "licenses": [
        "string"
      ],
      "request": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Validate User or Group action reference](actions/validate-user-or-group.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pushover/latest/actions/validate-user-or-group).

## Add User to Group



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushover/actions/add-user-to-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "group": "string",
    "user": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushover/actions/add-user-to-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "group": "string",
      "user": "string"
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
      "request": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Add User to Group action reference](actions/add-user-to-group.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pushover/latest/actions/add-user-to-group).
