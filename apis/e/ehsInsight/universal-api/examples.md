# EHS Insight Universal API Examples

These examples use the MindCloud API key and EHS Insight connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Attachment



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/get-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rowUid": "550e8400-e29b-41d4-a716-446655440000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/get-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rowUid": "550e8400-e29b-41d4-a716-446655440000"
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

See the full [Get Attachment action reference](actions/get-attachment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ehsInsight/latest/actions/get-attachment).

## Add Entity



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/add-entity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityName": "Asset"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/add-entity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityName": "Asset"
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

See the full [Add Entity action reference](actions/add-entity.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ehsInsight/latest/actions/add-entity).
