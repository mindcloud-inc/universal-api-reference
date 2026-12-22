# BSC Designer Universal API Examples

These examples use the MindCloud API key and BSC Designer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Request Count Limit Info



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-request-count-limit-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-request-count-limit-info/run', {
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
      "allowedCount": 1,
      "email": "ava@example.com",
      "error": {},
      "usedCount": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Request Count Limit Info action reference](actions/get-request-count-limit-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bSCDesigner/latest/actions/get-request-count-limit-info).

## Balance Scorecard



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/balance-scorecard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/balance-scorecard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string"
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
      "indicatorGuid": "string",
      "indicatorName": "Ava Chen",
      "newWeight": 1,
      "oldWeight": 1
    }
  ],
  "meta": {}
}
```

See the full [Balance Scorecard action reference](actions/balance-scorecard.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bSCDesigner/latest/actions/balance-scorecard).
