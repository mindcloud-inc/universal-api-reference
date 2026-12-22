# Vouchery.io Universal API Examples

These examples use the MindCloud API key and Vouchery.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User and Project



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/get-current-user-and-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/get-current-user-and-project/run', {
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

See the full [Get Current User and Project action reference](actions/get-current-user-and-project.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voucheryio/latest/actions/get-current-user-and-project).

## Confirm Redemption By Transaction ID



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/confirm-redemption-by-transaction-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/confirm-redemption-by-transaction-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": "string"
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

See the full [Confirm Redemption By Transaction ID action reference](actions/confirm-redemption-by-transaction-id.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voucheryio/latest/actions/confirm-redemption-by-transaction-id).
