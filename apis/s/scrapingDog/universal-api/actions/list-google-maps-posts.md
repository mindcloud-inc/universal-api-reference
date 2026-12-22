# ScrapingDog: List Google Maps Posts

Retrieves Google Maps posts through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-maps-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-maps-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-maps-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataId` | string | yes | Google Maps data_id value for the business or place. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "post_results": {
        "location_details": {
          "logo": "string",
          "name": "Ava Chen"
        },
        "next_page_token": "string",
        "post_data": {
          "date": "string",
          "description": "string",
          "image": "string",
          "link": "https://example.com"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `post_results` | object |  |
| `post_results.location_details` | object |  |
| `post_results.location_details.logo` | string |  |
| `post_results.location_details.name` | string |  |
| `post_results.next_page_token` | string |  |
| `post_results.post_data` | array<object> |  |
| `post_results.post_data.date` | string |  |
| `post_results.post_data.description` | string |  |
| `post_results.post_data.image` | string |  |
| `post_results.post_data.link` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_maps/posts` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-google-maps-posts.md) for the provider-specific parameters and requirements.

