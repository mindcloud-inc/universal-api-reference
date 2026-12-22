# Connecteam: Get Timesheet Totals

Retrieves detailed work records for each employee within a specified date range. This endpoint is designed to support payroll processing by providing total worked hours, categorized by pay rules and resource (if applied in the account settings). Ideal for integrating with external payroll systems to ensure accurate information. The pay rate will be presented in case it is defined within the account. If an automated unpaid break is applied, it will  be deducted from the total hours value. In order to retrieve approved paid time-off (PTO) and manual break information, please use the Get time activities endpoint. Hours will be presented in decimal format. The time period is limited to 45 days.

```
POST https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/get-timesheet-totals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Connecteam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/get-timesheet-totals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "timeClockId": 1,
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/get-timesheet-totals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "timeClockId": 1,
      "startDate": "string",
      "endDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timeClockId` | number | yes |  |
| `startDate` | string | yes |  |
| `endDate` | string | yes |  |
| `userIds` | array<number> | no | Accepts multiple values as an array. |
| `groupIds` | array<string> | no | Accepts multiple values as an array. |
| `jobIds` | array<string> | no | Accepts multiple values as an array. |
| `isApproved` | boolean | no |  |
| `isSubmitted` | boolean | no |  |
| `isLocked` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endDate": "string",
      "startDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endDate` | string |  |
| `startDate` | string |  |

## Native endpoint

Through the native Connecteam API, this operation is `GET /time-clock/v1/time-clocks/:timeClockId/timesheet` (base URL `https://api.connecteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-timesheet-totals.md) for the provider-specific parameters and requirements.

