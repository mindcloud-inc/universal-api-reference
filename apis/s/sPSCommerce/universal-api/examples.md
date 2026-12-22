# SPS Commerce Universal API Examples

These examples use the MindCloud API key and SPS Commerce connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Transaction

Retrieve a specific file.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/get-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filePath": "testout/fileName.dat"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/get-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filePath": "testout/fileName.dat"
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

See the full [Get Transaction action reference](actions/get-transaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sPSCommerce/latest/actions/get-transaction).

## Create Transaction

This API accepts a payload that initiates a new transaction.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/create-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filePath": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/create-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filePath": "string"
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
      "path": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Transaction action reference](actions/create-transaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sPSCommerce/latest/actions/create-transaction).
