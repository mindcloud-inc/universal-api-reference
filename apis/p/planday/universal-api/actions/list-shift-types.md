# Planday: List Shift Types

Retrieves a list of shift types from Planday.

```
POST https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-shift-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planday `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-shift-types/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-shift-types/run', {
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
| `isActive` | boolean | no |  |
| `limit` | number | no |  |
| `offset` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowBooking": true,
      "allowsBreaks": true,
      "color": "string",
      "id": 1,
      "includeInSchedulePrint": true,
      "isActive": true,
      "name": "Ava Chen",
      "paymentType": "string",
      "payPercentage": 1,
      "salaryCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowBooking` | boolean |  |
| `allowsBreaks` | boolean |  |
| `color` | string |  |
| `id` | number |  |
| `includeInSchedulePrint` | boolean |  |
| `isActive` | boolean |  |
| `name` | string |  |
| `paymentType` | string |  |
| `payPercentage` | number |  |
| `salaryCode` | string |  |

## Native endpoint

Through the native Planday API, this operation is `GET /scheduling/v1.0/shifttypes` (base URL `https://openapi.planday.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-shift-types.md) for the provider-specific parameters and requirements.

