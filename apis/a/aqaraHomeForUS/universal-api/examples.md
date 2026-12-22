# Aqara Home for US Universal API Examples

These examples use the MindCloud API key and Aqara Home for US connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Positions

Retrieves subordinate positions from Aqara Home for US.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForUS/actions/list-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForUS/actions/list-positions/run', {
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

See the full [List Positions action reference](actions/list-positions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aqaraHomeForUS/latest/actions/list-positions).

## Control Resource Device

Updates an Aqara device through resource controls.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForUS/actions/control-resource-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForUS/actions/control-resource-device/run', {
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

See the full [Control Resource Device action reference](actions/control-resource-device.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aqaraHomeForUS/latest/actions/control-resource-device).
