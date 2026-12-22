# InventoryBase: Load Template into Inspection

Updates an inspection in InventoryBase by loading a template.

```
POST https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/load-template-into-inspection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InventoryBase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/load-template-into-inspection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/load-template-into-inspection/run', {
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



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native InventoryBase API returns.

## Native endpoint

Through the native InventoryBase API, this operation is `PUT /inspections/:inspectionId/templates/:templateId` (base URL `https://api.inventorybase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/load-template-into-inspection.md) for the provider-specific parameters and requirements.

