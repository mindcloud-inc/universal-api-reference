# HoorayHR: Get Attendance Report

Retrieves an attendance report from HoorayHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/get-attendance-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoorayHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/get-attendance-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/get-attendance-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `startDate` | string | yes | The report start date in YYYY-MM-DD format. |
| `endDate` | string | yes | The report end date in YYYY-MM-DD format. It cannot be more than 31 days after the start date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balanceHours": 1,
      "leaveHours": 1,
      "scheduledHours": 1,
      "sickLeaveHours": 1,
      "userId": 1,
      "writtenHours": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balanceHours` | number |  |
| `leaveHours` | number |  |
| `scheduledHours` | number |  |
| `sickLeaveHours` | number |  |
| `userId` | number |  |
| `writtenHours` | number |  |

## Native endpoint

Through the native HoorayHR API, this operation is `GET /attendance-report` (base URL `https://api.hoorayhr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-attendance-report.md) for the provider-specific parameters and requirements.

