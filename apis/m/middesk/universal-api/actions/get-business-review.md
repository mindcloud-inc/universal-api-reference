# Middesk: Retrieve a review for a business

Retrieves a business review from Middesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-business-review/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Middesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-business-review/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-business-review/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | string | yes | ID of the business whose review you want to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignee": {},
      "completedAt": "string",
      "createdAt": "string",
      "id": "string",
      "object": "string",
      "tasks": [
        {}
      ],
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignee` | object |  |
| `completedAt` | string |  |
| `createdAt` | string |  |
| `id` | string |  |
| `object` | string |  |
| `tasks` | array<object> |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Middesk API, this operation is `GET /businesses/:business_id/review` (base URL `https://api.middesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-business-review.md) for the provider-specific parameters and requirements.

