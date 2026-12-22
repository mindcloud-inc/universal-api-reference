# Beds24: List Airbnb Reviews

Retrieves Airbnb guest reviews from Beds24.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-airbnb-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-airbnb-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-airbnb-reviews/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | number | yes | Beds24 room ID whose Airbnb reviews should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "overall_rating": 1,
      "public_review": "string",
      "reviewee_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Airbnb review ID. |
| `overall_rating` | number | Overall Airbnb review rating. |
| `public_review` | string | Public review text. |
| `reviewee_id` | string | Airbnb reviewee identifier. |

## Native endpoint

Through the native Beds24 API, this operation is `GET /channels/airbnb/reviews` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-airbnb-reviews.md) for the provider-specific parameters and requirements.

