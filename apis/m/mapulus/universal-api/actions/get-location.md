# Mapulus: Get Location

Retrieves a specific location from Mapulus.

```
POST https://connect.mindcloud.co/v2/universal/apps/mapulus/actions/get-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mapulus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mapulus/actions/get-location/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mapulus/actions/get-location/run', {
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
| `id` | string | yes | Location ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customAttributes": [
        {}
      ],
      "description": "string",
      "email": "ava@example.com",
      "externalId": "string",
      "focusForProfileId": "string",
      "geocodingError": true,
      "geocodingErrorType": "string",
      "id": "string",
      "label": "string",
      "lat": 1,
      "layerId": "string",
      "lon": 1,
      "mapId": "string",
      "object": "string",
      "phoneNumber": "string",
      "primaryImage": "string",
      "rating": 1,
      "ratingCount": 1,
      "ratingSource": "string",
      "title": "string",
      "travelContour": true,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | The formatted address. |
| `createdAt` | date | When the location was created. |
| `customAttributes` | array<object> | Custom attributes attached to the location. |
| `description` | string | The freeform description for the location. |
| `email` | string | The email address for the location. |
| `externalId` | string | The provider-side external identifier. |
| `focusForProfileId` | string | The routing profile focus identifier, when present. |
| `geocodingError` | boolean | Whether geocoding failed for the location. |
| `geocodingErrorType` | string | The geocoding error type, when present. |
| `id` | string | The location identifier. |
| `label` | string | The short label for the location. |
| `lat` | number | The latitude of the location. |
| `layerId` | string | The parent layer identifier. |
| `lon` | number | The longitude of the location. |
| `mapId` | string | The parent map identifier. |
| `object` | string | The resource type returned by Mapulus. |
| `phoneNumber` | string | The phone number for the location. |
| `primaryImage` | string | The primary image URL for the location. |
| `rating` | number | The location rating, when present. |
| `ratingCount` | number | The number of ratings, when present. |
| `ratingSource` | string | The rating source, when present. |
| `title` | string | The title of the location. |
| `travelContour` | boolean | Whether a travel contour is enabled. |
| `updatedAt` | date | When the location was last updated. |
| `website` | string | The website URL for the location. |

## Native endpoint

Through the native Mapulus API, this operation is `GET /api/v1/locations/:id` (base URL `https://api.mapulus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location.md) for the provider-specific parameters and requirements.

