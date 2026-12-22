# GoTeamup: Get Customer Membership Usage

Retrieves customer membership usage from GoTeamup.

```
POST https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/get-customer-membership-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoTeamup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/get-customer-membership-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/get-customer-membership-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The TeamUp customer membership ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "usagePeriods": [
        {
          "endDate": {},
          "maxUses": 1,
          "periodType": "string",
          "prorateAdjustment": {},
          "remainingCount": 1,
          "startDate": {},
          "usedCount": 1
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
| `usagePeriods[].endDate` | object |  |
| `usagePeriods[].maxUses` | number |  |
| `usagePeriods[].periodType` | string |  |
| `usagePeriods[].prorateAdjustment` | object |  |
| `usagePeriods[].remainingCount` | number |  |
| `usagePeriods[].startDate` | object |  |
| `usagePeriods[].usedCount` | number |  |

## Native endpoint

Through the native GoTeamup API, this operation is `GET /customer_memberships/:id/usage` (base URL `https://goteamup.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-membership-usage.md) for the provider-specific parameters and requirements.

