# ScrapingDog: List Google Maps Photos

Retrieves Google Maps photos through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-maps-photos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-maps-photos/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-maps-photos/run', {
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
      "categories": {
        "id": "string",
        "name": "Ava Chen"
      },
      "photos": {
        "image": "string",
        "thumbnail": "string"
      },
      "scrapingdog_pagination": {
        "next": "string",
        "next_page_token": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<object> |  |
| `categories.id` | string |  |
| `categories.name` | string |  |
| `photos` | array<object> |  |
| `photos.image` | string |  |
| `photos.thumbnail` | string |  |
| `scrapingdog_pagination` | object |  |
| `scrapingdog_pagination.next` | string |  |
| `scrapingdog_pagination.next_page_token` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_maps/photos` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-google-maps-photos.md) for the provider-specific parameters and requirements.

