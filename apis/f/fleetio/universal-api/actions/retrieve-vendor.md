# Fleetio: Retrieve Vendor

Retrieves a specific vendor from Fleetio.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-vendor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-vendor/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-vendor/run', {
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
| `id` | string | yes | The id of the relevant record |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archivedAt": {},
      "city": "string",
      "contactEmail": "ava@example.com",
      "contactName": {},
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
| `contactEmail` | string |  |
| `contactName` | object |  |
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

Through the native Fleetio API, this operation is `GET vendors/:id` (base URL `https://secure.fleetio.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-vendor.md) for the provider-specific parameters and requirements.

