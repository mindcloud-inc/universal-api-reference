# Dungeon Fighter Online: Search Set Items

Finds set items in Dungeon Fighter Online by set name.

```
POST https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-set-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dungeon Fighter Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-set-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "setItemName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-set-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "setItemName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `setItemName` | string | yes | Set item name search term. |
| `limit` | number | no | Maximum number of set items to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "setItemId": "string",
      "setItemName": "Ava Chen"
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

## Native endpoint

Through the native Dungeon Fighter Online API, this operation is `GET /df/setitems` (base URL `https://api.neople.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-set-items.md) for the provider-specific parameters and requirements.

