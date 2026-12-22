# FleetWire: List Listings

Retrieves listings from FleetWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/list-listings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FleetWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/list-listings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/list-listings/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "listings": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `listings` | array<object> | Listings visible to the authenticated tenant. |
| `success` | boolean | Whether FleetWire returned listings successfully. |

## Native endpoint

Through the native FleetWire API, this operation is `GET /api/v2/listings` (base URL `https://api.fleetwire.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-listings.md) for the provider-specific parameters and requirements.

