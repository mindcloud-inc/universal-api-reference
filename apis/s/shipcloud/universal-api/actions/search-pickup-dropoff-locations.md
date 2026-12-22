# Shipcloud: Search Pickup Dropoff Locations

Finds pickup dropoff locations in Shipcloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/search-pickup-dropoff-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipcloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/search-pickup-dropoff-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/search-pickup-dropoff-locations/run', {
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
| `carriers` | string | no | Restrict the search to one or more carriers. |
| `city` | string | no | City for address-based pickup/dropoff search. |
| `country` | string | no | ISO country code for address-based pickup/dropoff search. |
| `latitude` | number | no | Latitude for coordinate-based pickup/dropoff search. |
| `limit` | number | no | Maximum number of pickup/dropoff locations to return. |
| `longitude` | number | no | Longitude for coordinate-based pickup/dropoff search. |
| `radius` | number | no | Search radius around the coordinates. |
| `state` | string | no | State or region for address-based pickup/dropoff search. |
| `street` | string | no | Street for address-based pickup/dropoff search. |
| `zipCode` | string | no | ZIP or postal code for address-based pickup/dropoff search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier_code": "string",
      "city": "string",
      "country_code": "string",
      "distance": 1,
      "distance_unit_of_measure": "string",
      "house_number": "string",
      "latitude": 1,
      "longitude": 1,
      "name1": "Ava Chen",
      "pudo_additional_properties": [
        {}
      ],
      "pudo_hours": [
        {}
      ],
      "pudo_measurements": [
        {}
      ],
      "service_point_id": "string",
      "street1": "string",
      "telephone_number": "string",
      "zip_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier_code` | string |  |
| `city` | string |  |
| `country_code` | string |  |
| `distance` | number |  |
| `distance_unit_of_measure` | string |  |
| `house_number` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `name1` | string |  |
| `pudo_additional_properties` | array<object> |  |
| `pudo_hours` | array<object> |  |
| `pudo_measurements` | array<object> |  |
| `service_point_id` | string |  |
| `street1` | string |  |
| `telephone_number` | string |  |
| `zip_code` | string |  |

## Native endpoint

Through the native Shipcloud API, this operation is `GET /pickup_dropoff_locations` (base URL `https://api.shipcloud.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-pickup-dropoff-locations.md) for the provider-specific parameters and requirements.

