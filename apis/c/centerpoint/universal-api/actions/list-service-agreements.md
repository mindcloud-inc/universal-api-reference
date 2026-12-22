# Centerpoint: List Service Agreements



```
POST https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-service-agreements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centerpoint `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-service-agreements/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-service-agreements/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields[properties]` | string | no |  |
| `fields[buildings]` | string | no |  |
| `fields[companies]` | string | no |  |
| `fields[profiles]` | string | no |  |
| `fields[employees]` | string | no |  |
| `include` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "createdAt": "string",
        "custom": {
          "reachoutdate": "string",
          "type": "string"
        },
        "deletedAt": {},
        "frequency": "string",
        "name": "Ava Chen",
        "nextInspectionDate": "string",
        "note": {},
        "price": {},
        "startDate": "string",
        "terminatedAt": {},
        "updatedAt": "string"
      },
      "id": "string",
      "relationships": {
        "company": {
          "data": {
            "id": "string",
            "type": "string"
          }
        },
        "createdBy": {
          "data": {
            "id": "string",
            "type": "string"
          }
        },
        "profile": {
          "data": {}
        },
        "property": {
          "data": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.createdAt` | string |  |
| `attributes.custom.reachoutdate` | string |  |
| `attributes.custom.type` | string |  |
| `attributes.deletedAt` | object |  |
| `attributes.frequency` | string |  |
| `attributes.name` | string |  |
| `attributes.nextInspectionDate` | string |  |
| `attributes.note` | object |  |
| `attributes.price` | object |  |
| `attributes.startDate` | string |  |
| `attributes.terminatedAt` | object |  |
| `attributes.updatedAt` | string |  |
| `id` | string |  |
| `relationships.company.data.id` | string |  |
| `relationships.company.data.type` | string |  |
| `relationships.createdBy.data.id` | string |  |
| `relationships.createdBy.data.type` | string |  |
| `relationships.profile.data` | object |  |
| `relationships.property.data.id` | string |  |
| `relationships.property.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Centerpoint API, this operation is `GET service_agreements` (base URL `https://api.centerpointconnect.io/centerpoint/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-service-agreements.md) for the provider-specific parameters and requirements.

