# Flexopus: List Location Bookable Occupancy

Retrieves bookable occupancy for a Flexopus location.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-location-bookable-occupancy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexopus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-location-bookable-occupancy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-location-bookable-occupancy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationId` | number | yes | The ID of the location. |
| `details` | boolean | no | Include current and next booking details in the occupancy response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "id": "string",
          "location_name": "Ava Chen",
          "name": "Ava Chen",
          "occupied": true,
          "type": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].id` | string |  |
| `data[].location_name` | string |  |
| `data[].name` | string |  |
| `data[].occupied` | boolean |  |
| `data[].type` | number |  |

## Native endpoint

Through the native Flexopus API, this operation is `GET /locations/:location_id/bookables/occupancy` (base URL `{{credentials.tenantBaseUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-location-bookable-occupancy.md) for the provider-specific parameters and requirements.

