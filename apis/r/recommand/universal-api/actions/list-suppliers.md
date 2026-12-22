# Recommand: List Suppliers

Retrieves supplier records from the Recommand API.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/list-suppliers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/list-suppliers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/list-suppliers/run', {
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
| `search` | string | no | search parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "limit": 1,
        "page": 1,
        "total": 1,
        "totalPages": 1
      },
      "success": true,
      "suppliers": [
        {
          "createdAt": "string",
          "externalId": "string",
          "id": "string",
          "labels": [
            {}
          ],
          "name": "Ava Chen",
          "peppolAddresses": [
            "string"
          ],
          "teamId": "string",
          "updatedAt": "string",
          "vatNumber": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object |  |
| `pagination.limit` | number |  |
| `pagination.page` | number |  |
| `pagination.total` | number |  |
| `pagination.totalPages` | number |  |
| `success` | boolean |  |
| `suppliers` | array<object> |  |
| `suppliers[].createdAt` | string |  |
| `suppliers[].externalId` | string |  |
| `suppliers[].id` | string |  |
| `suppliers[].labels` | array<object> |  |
| `suppliers[].name` | string |  |
| `suppliers[].peppolAddresses` | array<string> |  |
| `suppliers[].teamId` | string |  |
| `suppliers[].updatedAt` | string |  |
| `suppliers[].vatNumber` | string |  |

## Native endpoint

Through the native Recommand API, this operation is `GET /api/v1/suppliers` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-suppliers.md) for the provider-specific parameters and requirements.

