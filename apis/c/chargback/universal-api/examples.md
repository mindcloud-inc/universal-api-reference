# Chargback Universal API Examples

These examples use the MindCloud API key and Chargback connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Business Accounts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargback/actions/list-business-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargback/actions/list-business-accounts/run', {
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
      "count": 1,
      "next": "string",
      "previous": "string",
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Business Accounts action reference](actions/list-business-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/chargback/latest/actions/list-business-accounts).

## Change Alert Status

Updates an existing alert status in Chargback.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargback/actions/change-alert-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "external_id": "string",
    "status": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargback/actions/change-alert-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "external_id": "string",
      "status": "string"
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
      "alert_id": "string",
      "message": "string",
      "new_status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Change Alert Status action reference](actions/change-alert-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/chargback/latest/actions/change-alert-status).
