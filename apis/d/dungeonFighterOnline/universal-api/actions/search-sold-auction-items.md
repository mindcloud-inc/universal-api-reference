# Dungeon Fighter Online: Search Sold Auction Items

Finds sold auction listings in Dungeon Fighter Online by item name.

```
POST https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-sold-auction-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dungeon Fighter Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-sold-auction-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-sold-auction-items/run', {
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
| `itemName` | string | yes | Sold auction item name search term. |
| `limit` | number | no | Maximum number of sold auction records to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "itemId": "string",
      "itemName": "Ava Chen",
      "price": 1,
      "soldDate": "2026-05-07T12:00:00.000Z",
      "unitPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `itemId` | string |  |
| `itemName` | string |  |
| `price` | number |  |
| `soldDate` | date |  |
| `unitPrice` | number |  |

## Native endpoint

Through the native Dungeon Fighter Online API, this operation is `GET /df/auction-sold` (base URL `https://api.neople.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-sold-auction-items.md) for the provider-specific parameters and requirements.

