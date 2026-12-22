# ArcSite: Search Projects

Finds projects in ArcSite using search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/search-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ArcSite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/search-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/search-projects/run', {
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
| `projectName` | string | no | Filter projects whose name contains this value. |
| `tags[]` | array<string> | no | Filter projects by tags. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customer": {
        "address": {
          "city": {},
          "county": {},
          "state": {},
          "street": {},
          "zipCode": {}
        },
        "email": {},
        "name": {},
        "phone": {},
        "secondEmail": {},
        "secondPhone": {}
      },
      "id": "string",
      "jobNumber": "string",
      "name": "Ava Chen",
      "salesRep": {
        "email": {},
        "name": {},
        "phone": {}
      },
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workSiteAddress": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `createdAt` | date |  |
| `customer.address.city` | object |  |
| `customer.address.county` | object |  |
| `customer.address.state` | object |  |
| `customer.address.street` | object |  |
| `customer.address.zipCode` | object |  |
| `customer.email` | object |  |
| `customer.name` | object |  |
| `customer.phone` | object |  |
| `customer.secondEmail` | object |  |
| `customer.secondPhone` | object |  |
| `id` | string |  |
| `jobNumber` | string |  |
| `name` | string |  |
| `salesRep.email` | object |  |
| `salesRep.name` | object |  |
| `salesRep.phone` | object |  |
| `updatedAt` | date |  |
| `workSiteAddress` | object |  |

## Native endpoint

Through the native ArcSite API, this operation is `POST /projects/search` (base URL `https://api.arcsite.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-projects.md) for the provider-specific parameters and requirements.

