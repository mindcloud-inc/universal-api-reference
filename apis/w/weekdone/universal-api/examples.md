# Weekdone Universal API Examples

These examples use the MindCloud API key and Weekdone connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Company Info

Retrieves company details from Weekdone.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/get-company-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/get-company-info/run', {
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
      "data": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Company Info action reference](actions/get-company-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/weekdone/latest/actions/get-company-info).

## Add Item Comment

Creates a comment on an item in Weekdone.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/add-item-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "comment": "string",
    "itemId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/add-item-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "comment": "string",
      "itemId": 1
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
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Item Comment action reference](actions/add-item-comment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/weekdone/latest/actions/add-item-comment).
