# Alto: Get Property Listing

Retrieves a property listing from Alto by property ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-property-listing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-property-listing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "propertyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-property-listing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "propertyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertyId` | string | yes | Unique Alto property identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bathrooms": 1,
      "bedrooms": 1,
      "displayAddress": "string",
      "market": "string",
      "price": 1,
      "propertyId": 1,
      "receptions": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bathrooms` | number |  |
| `bedrooms` | number |  |
| `displayAddress` | string |  |
| `market` | string |  |
| `price` | number |  |
| `propertyId` | number |  |
| `receptions` | number |  |

## Native endpoint

Through the native Alto API, this operation is `GET /listing/property/:propertyId` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-property-listing.md) for the provider-specific parameters and requirements.

