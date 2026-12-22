# Convertio Universal API Examples

These examples use the MindCloud API key and Convertio connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Conversions

Retrieves conversions and statuses from Convertio.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertio/actions/list-conversions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertio/actions/list-conversions/run', {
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
      "code": 1,
      "data": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Conversions action reference](actions/list-conversions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/convertio/latest/actions/list-conversions).

## Start Conversion

Starts a conversion in Convertio.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertio/actions/start-conversion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "outputFormat": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertio/actions/start-conversion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "outputFormat": "string"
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
      "code": 1,
      "data": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Start Conversion action reference](actions/start-conversion.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/convertio/latest/actions/start-conversion).
