# Dwolla Universal API Examples

These examples use the MindCloud API key and Dwolla connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Root

Retrieves the API root for accessible Dwolla resources.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-root/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-root/run', {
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
      "_links": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Root action reference](actions/get-root.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dwolla/latest/actions/get-root).

## Cancel Transfer

Cancels a pending transfer in Dwolla.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/cancel-transfer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/cancel-transfer/run', {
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
      "_links": {},
      "amount": {},
      "created": "string",
      "id": "string",
      "individualAchId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel Transfer action reference](actions/cancel-transfer.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dwolla/latest/actions/cancel-transfer).
