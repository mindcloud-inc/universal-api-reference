# Eventbrite: List Organization Venues

Retrieves organization venues from Eventbrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-organization-venues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventbrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-organization-venues/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-organization-venues/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | Organization identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "address1": "string",
        "address2": "string",
        "city": "string",
        "country": "string",
        "latitude": "string",
        "localizedAddressDisplay": "string",
        "localizedAreaDisplay": "string",
        "localizedMultiLineAddressDisplay": [
          "string"
        ],
        "longitude": "string",
        "postalCode": "string",
        "region": "string"
      },
      "ageRestriction": {},
      "capacity": {},
      "id": "string",
      "latitude": "string",
      "longitude": "string",
      "name": "Ava Chen",
      "resourceUri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.address1` | string |  |
| `address.address2` | string |  |
| `address.city` | string |  |
| `address.country` | string |  |
| `address.latitude` | string |  |
| `address.localizedAddressDisplay` | string |  |
| `address.localizedAreaDisplay` | string |  |
| `address.localizedMultiLineAddressDisplay[]` | string |  |
| `address.longitude` | string |  |
| `address.postalCode` | string |  |
| `address.region` | string |  |
| `ageRestriction` | object |  |
| `capacity` | object |  |
| `id` | string |  |
| `latitude` | string |  |
| `longitude` | string |  |
| `name` | string |  |
| `resourceUri` | string |  |

## Native endpoint

Through the native Eventbrite API, this operation is `GET /organizations/:organizationId/venues/` (base URL `https://www.eventbriteapi.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-venues.md) for the provider-specific parameters and requirements.

