# Labs64 NetLicensing Universal API Examples

These examples use the MindCloud API key and Labs64 NetLicensing connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Licensees



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/labs64NetLicensing/actions/list-licensees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/labs64NetLicensing/actions/list-licensees/run', {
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

See the full [List Licensees action reference](actions/list-licensees.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/labs64NetLicensing/latest/actions/list-licensees).

## Create Bundle



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/labs64NetLicensing/actions/create-bundle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/labs64NetLicensing/actions/create-bundle/run', {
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

See the full [Create Bundle action reference](actions/create-bundle.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/labs64NetLicensing/latest/actions/create-bundle).
