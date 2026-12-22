# More Good Reviews: List Customer Reviews

Retrieves reviews for a customer in More Good Reviews.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/list-customer-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a More Good Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/list-customer-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/list-customer-reviews/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The customer identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "has_reply": true,
      "id": 1,
      "is_duplicate": 1,
      "is_hidden": 1,
      "rating": {
        "color": "string",
        "default_image_link": "https://example.com",
        "icon": "string",
        "id": 1,
        "image_link": "https://example.com",
        "label": "string",
        "score": 1,
        "uuid": "string"
      },
      "review": "string",
      "review_html": "string",
      "reviewer": {
        "color": "string",
        "first_name": "Ava",
        "last_name": "Chen",
        "name": "Ava Chen"
      },
      "score": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number |  |
| `has_reply` | boolean |  |
| `id` | number |  |
| `is_duplicate` | number |  |
| `is_hidden` | number |  |
| `rating.color` | string |  |
| `rating.default_image_link` | string |  |
| `rating.icon` | string |  |
| `rating.id` | number |  |
| `rating.image_link` | string |  |
| `rating.label` | string |  |
| `rating.score` | number |  |
| `rating.uuid` | string |  |
| `review` | string |  |
| `review_html` | string |  |
| `reviewer.color` | string |  |
| `reviewer.first_name` | string |  |
| `reviewer.last_name` | string |  |
| `reviewer.name` | string |  |
| `score` | number |  |
| `uuid` | string |  |

## Native endpoint

Through the native More Good Reviews API, this operation is `GET /beacon/customers/:id/reviews` (base URL `https://api.moregoodreviews.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-reviews.md) for the provider-specific parameters and requirements.

