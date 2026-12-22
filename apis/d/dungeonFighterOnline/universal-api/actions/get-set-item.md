# Dungeon Fighter Online: Get Set Item

Retrieves set item details from Dungeon Fighter Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-set-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dungeon Fighter Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-set-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "setItemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-set-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "setItemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `setItemId` | string | yes | Dungeon Fighter set item ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "setItemId": "string",
      "setItemName": "Ava Chen",
      "setItemOption": [
        {}
      ],
      "setItems": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `setItemId` | string |  |
| `setItemName` | string |  |
| `setItemOption` | array<object> |  |
| `setItems` | array<object> |  |

## Native endpoint

Through the native Dungeon Fighter Online API, this operation is `GET /df/setitems/:setItemId` (base URL `https://api.neople.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-set-item.md) for the provider-specific parameters and requirements.

