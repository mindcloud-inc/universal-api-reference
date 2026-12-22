# Rakuten Advertising: Search advertisers

Finds advertisers in Rakuten Advertising by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/search-advertisers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rakuten Advertising `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/search-advertisers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/search-advertisers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "id": "string",
      "mid": "string",
      "name": "Ava Chen",
      "rawXml": "string",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `id` | string |  |
| `mid` | string |  |
| `name` | string |  |
| `rawXml` | string |  |
| `status` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Rakuten Advertising API, this operation is `GET /advertisersearch/1.0` (base URL `https://api.linksynergy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-advertisers.md) for the provider-specific parameters and requirements.

