# DataMerge: Move Item To Another List

Moves an item to another DataMerge list.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/move-item-to-another-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataMerge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/move-item-to-another-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectType": "string",
    "list": "string",
    "itemId": "string",
    "targetList": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/move-item-to-another-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectType": "string",
      "list": "string",
      "itemId": "string",
      "targetList": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectType` | string | yes |  |
| `list` | string | yes |  |
| `itemId` | string | yes |  |
| `targetList` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native DataMerge API returns.

## Native endpoint

Through the native DataMerge API, this operation is `POST /v1/lists/:object_type/:list/:item_id/move` (base URL `https://api.datamerge.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-item-to-another-list.md) for the provider-specific parameters and requirements.

