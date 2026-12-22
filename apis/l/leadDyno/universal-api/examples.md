# LeadDyno Universal API Examples

These examples use the MindCloud API key and LeadDyno connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Total Lead Count

Retrieves the total number of leads in LeadDyno.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-total-lead-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-total-lead-count/run', {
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
      "count": 1
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Total Lead Count action reference](actions/retrieve-total-lead-count.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/leadDyno/latest/actions/retrieve-total-lead-count).

## Approve Affiliate

Approves an affiliate account in LeadDyno.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/approve-affiliate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/approve-affiliate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "affiliate_code": "string",
      "affiliate_dashboard_url": "https://example.com",
      "affiliate_url": "https://example.com",
      "archived": true,
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": 1,
      "last_name": "Chen",
      "pending_approval": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Approve Affiliate action reference](actions/approve-affiliate.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/leadDyno/latest/actions/approve-affiliate).
