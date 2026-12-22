# Curator: List Ads

Retrieves ads and custom posts from Curator.

```
POST https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-ads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Curator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-ads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-ads/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `feedId` | string | no | Optional feed filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clickAction": "string",
      "feedId": "string",
      "id": "string",
      "name": "Ava Chen",
      "networkId": 1,
      "networkName": "Ava Chen",
      "positionRepeatInterval": 1,
      "positionRepeats": true,
      "positionStart": 1,
      "slug": "string",
      "status": "string",
      "text": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clickAction` | string |  |
| `feedId` | string |  |
| `id` | string |  |
| `name` | string |  |
| `networkId` | number |  |
| `networkName` | string |  |
| `positionRepeatInterval` | number |  |
| `positionRepeats` | boolean |  |
| `positionStart` | number |  |
| `slug` | string |  |
| `status` | string |  |
| `text` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Curator API, this operation is `GET /v1.2/ads` (base URL `https://api.curator.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ads.md) for the provider-specific parameters and requirements.

