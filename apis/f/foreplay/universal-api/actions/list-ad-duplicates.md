# Foreplay: List Ad Duplicates

Retrieves ads in Foreplay sharing an ad's creative.

```
POST https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/list-ad-duplicates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Foreplay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/list-ad-duplicates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/list-ad-duplicates/run', {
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
| `adId` | string | no | The ad ID to retrieve duplicates for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ad_id": "string",
      "avatar": "string",
      "brand_id": "string",
      "categories": [
        "string"
      ],
      "cta_title": "string",
      "cta_type": "string",
      "description": "string",
      "display_format": "string",
      "headline": "string",
      "id": "string",
      "image": "string",
      "languages": [
        "string"
      ],
      "link_url": "https://example.com",
      "live": true,
      "market_target": "string",
      "name": "Ava Chen",
      "persona": {
        "age": "string",
        "gender": "string"
      },
      "product_category": "string",
      "publisher_platform": [
        "string"
      ],
      "running_duration": {
        "days": 1
      },
      "started_running": 1,
      "thumbnail": "string",
      "type": "string",
      "video": "string",
      "video_duration": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ad_id` | string |  |
| `avatar` | string |  |
| `brand_id` | string |  |
| `categories[]` | string |  |
| `cta_title` | string |  |
| `cta_type` | string |  |
| `description` | string |  |
| `display_format` | string |  |
| `headline` | string |  |
| `id` | string |  |
| `image` | string |  |
| `languages[]` | string |  |
| `link_url` | string |  |
| `live` | boolean |  |
| `market_target` | string |  |
| `name` | string |  |
| `persona.age` | string |  |
| `persona.gender` | string |  |
| `product_category` | string |  |
| `publisher_platform[]` | string |  |
| `running_duration.days` | number |  |
| `started_running` | number |  |
| `thumbnail` | string |  |
| `type` | string |  |
| `video` | string |  |
| `video_duration` | number |  |

## Native endpoint

Through the native Foreplay API, this operation is `GET /api/ad/duplicates/{ad_id}` (base URL `https://public.api.foreplay.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ad-duplicates.md) for the provider-specific parameters and requirements.

