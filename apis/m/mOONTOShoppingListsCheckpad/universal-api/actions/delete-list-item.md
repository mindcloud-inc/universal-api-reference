# MOONTO Shopping Lists - Checkpad: Delete List Item

Deletes a shopping list item from Checkpad.

```
POST https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/delete-list-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MOONTO Shopping Lists - Checkpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/delete-list-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_id": "string",
    "item": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/delete-list-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "list_id": "string",
      "item": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `list_id` | string | yes | The ID of the MOONTO list containing the item. |
| `item` | string | yes | The item name to delete from the list. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MOONTO Shopping Lists - Checkpad API returns.

## Native endpoint

Through the native MOONTO Shopping Lists - Checkpad API, this operation is `DELETE /lists/{list_id}/delete` (base URL `https://api.moonto.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-list-item.md) for the provider-specific parameters and requirements.

