# Dungeon Fighter Online: Get Auction Item

Retrieves an auction listing from Dungeon Fighter Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-auction-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dungeon Fighter Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-auction-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "auctionNo": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-auction-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "auctionNo": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `auctionNo` | number | yes | Auction listing number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auctionNo": 1,
      "count": 1,
      "currentPrice": 1,
      "expireDate": "2026-05-07T12:00:00.000Z",
      "itemId": "string",
      "itemName": "Ava Chen",
      "unitPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auctionNo` | number |  |
| `count` | number |  |
| `currentPrice` | number |  |
| `expireDate` | date |  |
| `itemId` | string |  |
| `itemName` | string |  |
| `unitPrice` | number |  |

## Native endpoint

Through the native Dungeon Fighter Online API, this operation is `GET /df/auction/:auctionNo` (base URL `https://api.neople.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-auction-item.md) for the provider-specific parameters and requirements.

