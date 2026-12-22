# Centerpoint: Get Building



```
POST https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-building/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centerpoint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-building/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "BUILDING_ID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-building/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "BUILDING_ID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `BUILDING_ID` | number | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields[properties]` | string | no |  |
| `fields[buildings]` | string | no |  |
| `include` | string | no | e.g. property,divisions,divisions.outlines,divisions.productTemplateTag |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "country": "string",
        "county": "string",
        "createdAt": "string",
        "deletedAt": {},
        "imageId": {},
        "inspectedAt": {},
        "latitude": 1,
        "locality": "string",
        "longitude": 1,
        "placeId": "string",
        "postalCode": "string",
        "propertyId": 1,
        "region": "string",
        "streetAddress": "string",
        "subpremise": {},
        "timezone": "string",
        "updatedAt": "string"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.country` | string |  |
| `attributes.county` | string |  |
| `attributes.createdAt` | string |  |
| `attributes.deletedAt` | object |  |
| `attributes.imageId` | object |  |
| `attributes.inspectedAt` | object |  |
| `attributes.latitude` | number |  |
| `attributes.locality` | string |  |
| `attributes.longitude` | number |  |
| `attributes.placeId` | string |  |
| `attributes.postalCode` | string |  |
| `attributes.propertyId` | number |  |
| `attributes.region` | string |  |
| `attributes.streetAddress` | string |  |
| `attributes.subpremise` | object |  |
| `attributes.timezone` | string |  |
| `attributes.updatedAt` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Centerpoint API, this operation is `GET buildings/:BUILDING_ID` (base URL `https://api.centerpointconnect.io/centerpoint/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-building.md) for the provider-specific parameters and requirements.

