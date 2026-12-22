# ProdPad: List Feedback

Retrieves feedback from ProdPad.

```
POST https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProdPad `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-feedback/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-feedback/run', {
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
| `groupBy` | string | no |  |
| `state` | string | no |  |
| `company` | string | no |  |
| `customer` | string | no |  |
| `product` | string | no |  |
| `persona` | string | no |  |
| `jobRole` | string | no |  |
| `tags` | string | no | Accepts multiple values in one string, delimited by `,`. |
| `hasIdeas` | boolean | no |  |
| `externalId` | string | no |  |
| `externalUrl` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "added_by": {
        "display_name": "Ava Chen",
        "id": 1,
        "username": "Ava Chen"
      },
      "created_at": "2026-05-07T12:00:00.000Z",
      "customer": {
        "about": "string",
        "created_at": "2026-05-07T12:00:00.000Z",
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen",
        "updated_at": "2026-05-07T12:00:00.000Z"
      },
      "feedback": "string",
      "id": 1,
      "source": "string",
      "state": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `added_by.display_name` | string |  |
| `added_by.id` | number |  |
| `added_by.username` | string |  |
| `created_at` | date |  |
| `customer.about` | string |  |
| `customer.created_at` | date |  |
| `customer.email` | string |  |
| `customer.id` | number |  |
| `customer.name` | string |  |
| `customer.updated_at` | date |  |
| `feedback` | string |  |
| `id` | number |  |
| `source` | string |  |
| `state` | string |  |
| `updated_at` | date |  |
| `uuid` | string |  |

## Native endpoint

Through the native ProdPad API, this operation is `GET /feedbacks` (base URL `https://api.prodpad.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-feedback.md) for the provider-specific parameters and requirements.

