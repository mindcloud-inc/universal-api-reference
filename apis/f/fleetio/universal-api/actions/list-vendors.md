# Fleetio: List Vendors

Retrieves a list of vendors from Fleetio.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/list-vendors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/list-vendors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/list-vendors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "archivedAt": {},
      "city": "string",
      "contactEmail": {},
      "contactName": "Ava Chen",
      "contactPhone": {},
      "country": "string",
      "createdAt": "string",
      "externalId": {},
      "fuel": true,
      "id": 1,
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "notes": {},
      "parts": true,
      "phone": "string",
      "postalCode": "string",
      "region": "string",
      "service": true,
      "streetAddress": "string",
      "streetAddressLine2": {},
      "updatedAt": "string",
      "vehicle": true,
      "website": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archivedAt` | object |  |
| `city` | string |  |
| `contactEmail` | object |  |
| `contactName` | string |  |
| `contactPhone` | object |  |
| `country` | string |  |
| `createdAt` | string |  |
| `externalId` | object |  |
| `fuel` | boolean |  |
| `id` | number |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `name` | string |  |
| `notes` | object |  |
| `parts` | boolean |  |
| `phone` | string |  |
| `postalCode` | string |  |
| `region` | string |  |
| `service` | boolean |  |
| `streetAddress` | string |  |
| `streetAddressLine2` | object |  |
| `updatedAt` | string |  |
| `vehicle` | boolean |  |
| `website` | object |  |

## Native endpoint

Through the native Fleetio API, this operation is `GET vendors` (base URL `https://secure.fleetio.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vendors.md) for the provider-specific parameters and requirements.

