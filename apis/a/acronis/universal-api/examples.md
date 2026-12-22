# Acronis Universal API Examples

These examples use the MindCloud API key and Acronis connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Tenants

Retrieves a list of tenants from Acronis.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acronis/actions/list-tenants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acronis/actions/list-tenants/run', {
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

See the full [List Tenants action reference](actions/list-tenants.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/acronis/latest/actions/list-tenants).

## Apply Protection Plan To Resources

Applies a protection plan to resources in Acronis.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acronis/actions/apply-protection-plan-to-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acronis/actions/apply-protection-plan-to-resources/run', {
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

See the full [Apply Protection Plan To Resources action reference](actions/apply-protection-plan-to-resources.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/acronis/latest/actions/apply-protection-plan-to-resources).
