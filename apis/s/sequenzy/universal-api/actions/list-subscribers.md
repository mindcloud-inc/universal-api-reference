# Sequenzy: List Subscribers

Retrieves a paginated list of subscribers from Sequenzy.

```
POST https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sequenzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/list-subscribers/run', {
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
| `email` | string | no | Filter by partial email match. |
| `limit` | string | no | Items per page. Max 100. |
| `page` | string | no | Page number. |
| `status` | string | no | Filter by subscriber status. |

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
      "subscribers": {
        "createdAt": "string",
        "customAttributes": {},
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string",
        "lastName": "Chen",
        "status": "string",
        "tags": [
          "string"
        ],
        "updatedAt": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination.limit` | number |  |
| `pagination.page` | number |  |
| `pagination.total` | number |  |
| `pagination.totalPages` | number |  |
| `subscribers` | array<object> |  |
| `subscribers.createdAt` | string |  |
| `subscribers.customAttributes` | object |  |
| `subscribers.email` | string |  |
| `subscribers.firstName` | string |  |
| `subscribers.id` | string |  |
| `subscribers.lastName` | string |  |
| `subscribers.status` | string |  |
| `subscribers.tags` | array<string> |  |
| `subscribers.updatedAt` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Sequenzy API, this operation is `GET /subscribers` (base URL `https://api.sequenzy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

