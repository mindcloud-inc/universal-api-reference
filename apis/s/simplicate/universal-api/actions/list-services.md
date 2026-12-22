# Simplicate: List Services



```
POST https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/list-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplicate `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/list-services/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/list-services/run', {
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
      "amount": "string",
      "createdAt": "string",
      "explanation": "string",
      "hourTypes": [
        {
          "billable": true,
          "budgetedAmount": 1,
          "hourstype": {
            "blocked": true,
            "color": "string",
            "id": "string",
            "label": "string",
            "type": "string"
          },
          "id": "string",
          "tariff": 1
        }
      ],
      "id": "string",
      "invoiceInInstallments": true,
      "invoiceMethod": "string",
      "name": "Ava Chen",
      "projectId": "string",
      "startDate": "string",
      "status": "string",
      "trackCost": true,
      "trackHours": true,
      "updatedAt": "string",
      "vatClass": {
        "id": "string",
        "name": "Ava Chen",
        "percentage": 1
      },
      "writeHoursStartDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `createdAt` | string |  |
| `explanation` | string |  |
| `hourTypes[].billable` | boolean |  |
| `hourTypes[].budgetedAmount` | number |  |
| `hourTypes[].hourstype.blocked` | boolean |  |
| `hourTypes[].hourstype.color` | string |  |
| `hourTypes[].hourstype.id` | string |  |
| `hourTypes[].hourstype.label` | string |  |
| `hourTypes[].hourstype.type` | string |  |
| `hourTypes[].id` | string |  |
| `hourTypes[].tariff` | number |  |
| `id` | string |  |
| `invoiceInInstallments` | boolean |  |
| `invoiceMethod` | string |  |
| `name` | string |  |
| `projectId` | string |  |
| `startDate` | string |  |
| `status` | string |  |
| `trackCost` | boolean |  |
| `trackHours` | boolean |  |
| `updatedAt` | string |  |
| `vatClass.id` | string |  |
| `vatClass.name` | string |  |
| `vatClass.percentage` | number |  |
| `writeHoursStartDate` | string |  |

## Native endpoint

Through the native Simplicate API, this operation is `GET /projects/service` (base URL `https://{{credentials.subdomain}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-services.md) for the provider-specific parameters and requirements.

