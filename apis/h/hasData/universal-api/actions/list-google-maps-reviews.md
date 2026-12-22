# HasData: List Google Maps Reviews

Retrieves Google Maps reviews from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-google-maps-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-google-maps-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-google-maps-reviews/run', {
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
| `dataId` | string | no | Google Maps data ID. Either Data ID or Place ID should be set. |
| `nextPageToken` | string | no | Token for the next page of reviews. |
| `placeId` | string | no | Google Maps place ID. Either Data ID or Place ID should be set. |
| `sortBy` | string | no | Sorting option for reviews. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "placeInfo": {},
      "requestMetadata": {},
      "reviews": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object |  |
| `placeInfo` | object |  |
| `requestMetadata` | object |  |
| `reviews` | array<object> |  |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/google-maps/reviews` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-google-maps-reviews.md) for the provider-specific parameters and requirements.

