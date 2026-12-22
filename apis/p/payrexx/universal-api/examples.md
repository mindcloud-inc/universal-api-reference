# Payrexx Universal API Examples

These examples use the MindCloud API key and Payrexx connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Designs

Retrieves designs from Payrexx.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/list-designs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/list-designs/run', {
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

See the full [List Designs action reference](actions/list-designs.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/payrexx/latest/actions/list-designs).

## Cancel Waiting Transaction

Cancels a waiting transaction in Payrexx.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/cancel-waiting-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/cancel-waiting-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "123456"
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

See the full [Cancel Waiting Transaction action reference](actions/cancel-waiting-transaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/payrexx/latest/actions/cancel-waiting-transaction).
