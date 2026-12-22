# FleetWire: Get Listing Availability

Retrieves listing availability from FleetWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/get-listing-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FleetWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/get-listing-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/get-listing-availability/run', {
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
| `end` | string | no | End datetime for the availability check. |
| `listingId` | string | no | Optional FleetWire listing identifier to scope availability. |
| `start` | string | no | Start datetime for the availability check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "listings": [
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
| `listings` | array<object> | Listings annotated with availability information for the requested time range. |

## Native endpoint

Through the native FleetWire API, this operation is `GET /api/v2/listings/availability` (base URL `https://api.fleetwire.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-listing-availability.md) for the provider-specific parameters and requirements.

