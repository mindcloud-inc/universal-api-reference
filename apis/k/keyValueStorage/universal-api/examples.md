# Key Value Storage Universal API Examples

These examples use the MindCloud API key and Key Value Storage connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Value



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyValueStorage/actions/get-value/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyValueStorage/actions/get-value/run', {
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
      "createdOn": "string",
      "found": true,
      "key": "string",
      "namespace": "Ava Chen",
      "updatedOn": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Value action reference](actions/get-value.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/keyValueStorage/latest/actions/get-value).

## Set Value



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyValueStorage/actions/set-value/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keyValueStorage/actions/set-value/run', {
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
      "key": "string",
      "namespace": "Ava Chen",
      "updatedOn": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [Set Value action reference](actions/set-value.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/keyValueStorage/latest/actions/set-value).
