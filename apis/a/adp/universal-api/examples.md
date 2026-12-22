# ADP Universal API Examples

These examples use the MindCloud API key and ADP connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Business Units

Associate Business Units

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-business-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-business-units/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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

See the full [List Business Units action reference](actions/list-business-units.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/adp/latest/actions/list-business-units).

## Create Payroll Batch



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/create-payroll-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyCode": "string",
    "batchID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adp/actions/create-payroll-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyCode": "string",
      "batchID": "string"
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

See the full [Create Payroll Batch action reference](actions/create-payroll-batch.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/adp/latest/actions/create-payroll-batch).
