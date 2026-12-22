# GoDaddy CRM Universal API Examples

These examples use the MindCloud API key and GoDaddy CRM connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Orders

Retrieves customer orders from your GoDaddy account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/list-orders/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [List Orders action reference](actions/list-orders.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goDaddyCRM/latest/actions/list-orders).

## Add DNS Records

Adds DNS records to a GoDaddy domain.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/add-dns-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com",
    "records[].type": "A",
    "records[].name": "@",
    "records[].data": "203.0.113.10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/add-dns-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "example.com",
      "records[].type": "A",
      "records[].name": "@",
      "records[].data": "203.0.113.10"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add DNS Records action reference](actions/add-dns-records.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goDaddyCRM/latest/actions/add-dns-records).
