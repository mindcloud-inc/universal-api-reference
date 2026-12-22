# Asset Panda Universal API Examples

These examples use the MindCloud API key and Asset Panda connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Self Details

Retrieves your user details from Asset Panda.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assetPanda/actions/retrieve-self-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assetPanda/actions/retrieve-self-details/run', {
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

See the full [Retrieve Self Details action reference](actions/retrieve-self-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/assetPanda/latest/actions/retrieve-self-details).

## Archive Objects

Archives objects in Asset Panda.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assetPanda/actions/archive-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assetPanda/actions/archive-objects/run', {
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

See the full [Archive Objects action reference](actions/archive-objects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/assetPanda/latest/actions/archive-objects).
