# Pantry: Delete Basket

Deletes an existing basket from Pantry.

```
POST https://connect.mindcloud.co/v2/universal/apps/pantry/actions/delete-basket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pantry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pantry/actions/delete-basket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "basketName": "ProjectSettings"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pantry/actions/delete-basket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "basketName": "ProjectSettings"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `basketName` | string | yes | Name of the basket to delete. Example: `ProjectSettings`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pantry API returns.

## Native endpoint

Through the native Pantry API, this operation is `DELETE /pantry/:pantryId/basket/:basketName` (base URL `https://getpantry.cloud/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-basket.md) for the provider-specific parameters and requirements.

