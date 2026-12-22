# Trackabi: List Members

Retrieves company members from Trackabi.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trackabi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-members/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "address": "string",
          "avatar": "string",
          "billableRate": {
            "amount": "string",
            "currency": "string"
          },
          "birthdate": "string",
          "education": "string",
          "email": "ava@example.com",
          "emergencyContact": "string",
          "emergencyPhone": "string",
          "firstName": "Ava",
          "id": 1,
          "lastName": "Chen",
          "leaveAllowance": 1,
          "notes": "string",
          "payRate": {
            "amount": "string",
            "currency": "string"
          },
          "personalEmail": "ava@example.com",
          "phone": "string"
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
| `[].address` | string |  |
| `[].avatar` | string |  |
| `[].billableRate.amount` | string |  |
| `[].billableRate.currency` | string |  |
| `[].birthdate` | string |  |
| `[].education` | string |  |
| `[].email` | string |  |
| `[].emergencyContact` | string |  |
| `[].emergencyPhone` | string |  |
| `[].firstName` | string |  |
| `[].id` | number |  |
| `[].lastName` | string |  |
| `[].leaveAllowance` | number |  |
| `[].notes` | string |  |
| `[].payRate.amount` | string |  |
| `[].payRate.currency` | string |  |
| `[].personalEmail` | string |  |
| `[].phone` | string |  |

## Native endpoint

Through the native Trackabi API, this operation is `GET /api/v1/members` (base URL `https://api.trackabi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-members.md) for the provider-specific parameters and requirements.

