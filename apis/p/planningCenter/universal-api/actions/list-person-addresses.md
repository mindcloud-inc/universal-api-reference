# Planning Center: List Person Addresses

Retrieves addresses for a person in Planning Center.

```
POST https://connect.mindcloud.co/v2/universal/apps/planningCenter/actions/list-person-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planning Center `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planningCenter/actions/list-person-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planningCenter/actions/list-person-addresses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personId": "string"
    },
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
| `personId` | string | yes |  |
| `where.city` | string | no |  |
| `where.countryCode` | string | no |  |
| `where.location` | string | no |  |
| `where.primary` | boolean | no |  |
| `where.state` | string | no |  |
| `where.streetLine1` | string | no |  |
| `where.streetLine2` | string | no |  |
| `where.zip` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `order` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "city": "string",
        "countryCode": "string",
        "countryName": "Ava Chen",
        "createdAt": "2026-05-07T12:00:00.000Z",
        "location": "string",
        "primary": true,
        "state": "string",
        "streetLine1": "string",
        "streetLine2": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z",
        "zip": "string"
      },
      "id": "string",
      "relationships": {
        "person": {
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
| `attributes.city` | string |  |
| `attributes.countryCode` | string |  |
| `attributes.countryName` | string |  |
| `attributes.createdAt` | date |  |
| `attributes.location` | string |  |
| `attributes.primary` | boolean |  |
| `attributes.state` | string |  |
| `attributes.streetLine1` | string |  |
| `attributes.streetLine2` | string |  |
| `attributes.updatedAt` | date |  |
| `attributes.zip` | string |  |
| `id` | string |  |
| `relationships.person.data.id` | string |  |
| `relationships.person.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Planning Center API, this operation is `GET /people/v2/people/:person_id/addresses` (base URL `https://api.planningcenteronline.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-person-addresses.md) for the provider-specific parameters and requirements.

