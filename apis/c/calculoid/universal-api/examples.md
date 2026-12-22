# Calculoid Universal API Examples

These examples use the MindCloud API key and Calculoid connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Calculator



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-calculator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calculatorId": "109359"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-calculator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "calculatorId": "109359"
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
      "alerts": [
        {
          "msg": "string",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Calculator action reference](actions/get-calculator.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/calculoid/latest/actions/get-calculator).

## Copy Calculator



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/copy-calculator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calculatorId": "109359"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/copy-calculator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "calculatorId": "109359"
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
      "alerts": [
        {
          "msg": "string",
          "type": "string"
        }
      ],
      "id": 1
    }
  ],
  "meta": {}
}
```

See the full [Copy Calculator action reference](actions/copy-calculator.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/calculoid/latest/actions/copy-calculator).
