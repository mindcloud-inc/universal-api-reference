# MOONTO Shopping Lists - Checkpad: Get List Details

Retrieves shopping list details from Checkpad.

```
POST https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/get-list-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MOONTO Shopping Lists - Checkpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/get-list-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/get-list-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "list_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `list_id` | string | yes | The ID of the MOONTO list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "list_id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `list_id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native MOONTO Shopping Lists - Checkpad API, this operation is `GET /lists/{list_id}` (base URL `https://api.moonto.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list-details.md) for the provider-specific parameters and requirements.

