# Revi.io Reviews: Get Reviews

Retrieves reviews from Revi.io Reviews.

```
POST https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/get-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revi.io Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/get-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/get-reviews/run', {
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
| `fromId` | string | no | Return reviews with an id_comment greater than this value. |
| `toId` | string | no | Return reviews with an id_comment lower than this value. |
| `fromDate` | string | no | Return reviews after this date or datetime boundary. |
| `toDate` | string | no | Return reviews before this date or datetime boundary. |
| `equalToRating` | number | no | Return reviews with a rating equal to this value. |
| `greaterThanRating` | number | no | Return reviews with a rating greater than this value. |
| `idProduct` | string | no | Filter reviews for a specific product id. |
| `idStore` | string | no | Marketplace store id or comma-separated store ids. |
| `limit` | number | no | Maximum number of reviews to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Envelope containing the returned reviews array. |
| `success` | boolean | Whether the reviews request succeeded. |

## Native endpoint

Through the native Revi.io Reviews API, this operation is `GET /reviews` (base URL `https://api.revi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reviews.md) for the provider-specific parameters and requirements.

