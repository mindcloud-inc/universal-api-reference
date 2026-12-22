# Dungeon Fighter Online: Get Avatar Market Sale

Retrieves an avatar market listing from Dungeon Fighter Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-avatar-market-sale/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dungeon Fighter Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-avatar-market-sale/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "goodsNo": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/get-avatar-market-sale/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "goodsNo": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `goodsNo` | number | yes | Avatar market goods number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": [
        {}
      ],
      "avatarCount": 1,
      "avatarRarity": "string",
      "goodsNo": 1,
      "hashtag": [
        "string"
      ],
      "price": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | array<object> |  |
| `avatarCount` | number |  |
| `avatarRarity` | string |  |
| `goodsNo` | number |  |
| `hashtag` | array<string> |  |
| `price` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Dungeon Fighter Online API, this operation is `GET /df/avatar-market/sale/:goodsNo` (base URL `https://api.neople.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-avatar-market-sale.md) for the provider-specific parameters and requirements.

