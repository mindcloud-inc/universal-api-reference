# Dungeon Fighter Online: Search Avatar Market Sold Items

Finds sold avatar market listings in Dungeon Fighter Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-avatar-market-sold-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dungeon Fighter Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-avatar-market-sold-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hashtag": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/search-avatar-market-sold-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hashtag": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hashtag` | string | yes | Sold avatar market hashtag search term. |
| `limit` | number | no | Maximum number of sold avatar market records to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarCount": 1,
      "avatarRarity": "string",
      "goodsNo": 1,
      "hashtag": [
        "string"
      ],
      "price": 1,
      "soldDate": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarCount` | number |  |
| `avatarRarity` | string |  |
| `goodsNo` | number |  |
| `hashtag` | array<string> |  |
| `price` | number |  |
| `soldDate` | date |  |
| `title` | string |  |

## Native endpoint

Through the native Dungeon Fighter Online API, this operation is `GET /df/avatar-market/sold` (base URL `https://api.neople.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-avatar-market-sold-items.md) for the provider-specific parameters and requirements.

