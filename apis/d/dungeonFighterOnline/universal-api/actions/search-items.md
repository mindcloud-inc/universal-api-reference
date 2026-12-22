# Dungeon Fighter Online: Search Items

Finds items in Dungeon Fighter Online by item name.

```
POST https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dungeon Fighter Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemName` | string | yes | Item name search term. |
| `limit` | number | no | Maximum number of items to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "itemAvailableLevel": 1,
      "itemId": "string",
      "itemName": "Ava Chen",
      "itemRarity": "string",
      "itemType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itemAvailableLevel` | number |  |
| `itemId` | string |  |
| `itemName` | string |  |
| `itemRarity` | string |  |
| `itemType` | string |  |

## Native endpoint

Through the native Dungeon Fighter Online API, this operation is `GET /df/items` (base URL `https://api.neople.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-items.md) for the provider-specific parameters and requirements.

