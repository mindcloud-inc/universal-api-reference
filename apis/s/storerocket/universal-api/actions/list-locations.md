# Storerocket: List Locations



```
POST https://connect.mindcloud.co/v2/universal/apps/storerocket/actions/list-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storerocket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storerocket/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storerocket/actions/list-locations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The StoreRocket project ID that owns the locations. |
| `page` | number | no | Page number for the paginated locations list. |
| `limit` | number | no | Maximum number of locations returned per page. Verified live against the StoreRocket API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "addressLine1": "string",
      "addressLine2": "string",
      "callsToAction": [
        {}
      ],
      "city": "string",
      "country": "string",
      "coverImageUrl": "https://example.com",
      "displayAddress": "string",
      "email": "ava@example.com",
      "facebook": "string",
      "fields": [
        {}
      ],
      "filters": [
        {}
      ],
      "hours": {},
      "id": "string",
      "instagram": "string",
      "lat": 1,
      "lng": 1,
      "locationType": "string",
      "markerUrl": "https://example.com",
      "name": "Ava Chen",
      "phone": "string",
      "postcode": "string",
      "slug": "string",
      "state": "string",
      "twitter": "string",
      "url": "https://example.com",
      "visible": true,
      "yelp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `addressLine1` | string |  |
| `addressLine2` | string |  |
| `callsToAction` | array<object> |  |
| `city` | string |  |
| `country` | string |  |
| `coverImageUrl` | string |  |
| `displayAddress` | string |  |
| `email` | string |  |
| `facebook` | string |  |
| `fields` | array<object> |  |
| `filters` | array<object> |  |
| `hours` | object |  |
| `id` | string |  |
| `instagram` | string |  |
| `lat` | number |  |
| `lng` | number |  |
| `locationType` | string |  |
| `markerUrl` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `postcode` | string |  |
| `slug` | string |  |
| `state` | string |  |
| `twitter` | string |  |
| `url` | string |  |
| `visible` | boolean |  |
| `yelp` | string |  |

## Native endpoint

Through the native Storerocket API, this operation is `GET /projects/:projectId/locations` (base URL `https://storerocket.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-locations.md) for the provider-specific parameters and requirements.

