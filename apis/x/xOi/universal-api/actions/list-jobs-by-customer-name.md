# XOi: List Jobs by Customer Name



```
POST https://connect.mindcloud.co/v2/universal/apps/xOi/actions/list-jobs-by-customer-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XOi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xOi/actions/list-jobs-by-customer-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerName": "Ava Chen"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xOi/actions/list-jobs-by-customer-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerName": "Ava Chen"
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
| `customerName` | string | yes | XOi customer name input. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigneeIds": [
        "string"
      ],
      "completedAt": "string",
      "createdAt": "string",
      "customerEmail": "ava@example.com",
      "customerName": "Ava Chen",
      "id": "string",
      "jobLocation": "string",
      "workOrderNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigneeIds` | array<string> |  |
| `completedAt` | string | Job completion timestamp |
| `createdAt` | string | Job creation timestamp |
| `customerEmail` | string |  |
| `customerName` | string |  |
| `id` | string | XOi job ID |
| `jobLocation` | string |  |
| `workOrderNumber` | string |  |

## Native endpoint

Through the native XOi API, this operation is `POST https://gql-jobs-external.xoi.io/graphql` (base URL `https://gql-jobs-external.xoi.io/graphql`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-jobs-by-customer-name.md) for the provider-specific parameters and requirements.

