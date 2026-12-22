# Lodgify: List Available Rooms

Retrieves available room types from Lodgify.

```
POST https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/list-available-rooms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lodgify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/list-available-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "779887"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/list-available-rooms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "779887"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Example: `779887`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adultsOnly": true,
      "amenities": {},
      "area": 1,
      "areaUnit": "string",
      "bathrooms": 1,
      "bedrooms": 1,
      "breakfastIncluded": true,
      "description": "string",
      "hasMealPlan": true,
      "hasParking": true,
      "hasWifi": true,
      "id": 1,
      "images": [
        {}
      ],
      "imageUrl": "https://example.com",
      "maxPeople": 1,
      "maxPrice": 1,
      "minPrice": 1,
      "name": "Ava Chen",
      "originalMaxPrice": 1,
      "originalMinPrice": 1,
      "petsAllowed": true,
      "priceUnitInDays": 1,
      "showAdditionalKeyFacts": true,
      "units": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adultsOnly` | boolean | Whether the room is adults only. |
| `amenities` | object | Grouped room amenities. |
| `area` | number | Room area value. |
| `areaUnit` | string | Area measurement unit. |
| `bathrooms` | number | Bathroom count. |
| `bedrooms` | number | Bedroom count. |
| `breakfastIncluded` | boolean | Whether breakfast is included. |
| `description` | string | Room description. |
| `hasMealPlan` | boolean | Whether a meal plan is available. |
| `hasParking` | boolean | Whether parking is available. |
| `hasWifi` | boolean | Whether Wi-Fi is available. |
| `id` | number | Room ID. |
| `images` | array<object> | Room image list. |
| `imageUrl` | string | Primary room image URL. |
| `maxPeople` | number | Maximum guest capacity. |
| `maxPrice` | number | Maximum price. |
| `minPrice` | number | Minimum price. |
| `name` | string | Room name. |
| `originalMaxPrice` | number | Original maximum price before discounts. |
| `originalMinPrice` | number | Original minimum price before discounts. |
| `petsAllowed` | boolean | Whether pets are allowed. |
| `priceUnitInDays` | number | Price unit duration in days. |
| `showAdditionalKeyFacts` | boolean | Whether extra key facts should be shown. |
| `units` | number | Number of units. |

## Native endpoint

Through the native Lodgify API, this operation is `GET /v2/properties/:id/rooms` (base URL `https://api.lodgify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-rooms.md) for the provider-specific parameters and requirements.

