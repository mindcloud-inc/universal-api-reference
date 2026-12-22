# HR Partner: Get Timesheet



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-timesheet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-timesheet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employee": "string",
    "sequence": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-timesheet/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employee": "string",
      "sequence": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employee` | string | yes | Employee code to fetch a single timesheet for. |
| `sequence` | string | yes | Exact timesheet sequence label, such as Mon, 01 Jan 2024 to Sun, 07 Jan 2024. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approvingUser": "string",
      "closingDate": "2026-05-07T12:00:00.000Z",
      "details": [
        {}
      ],
      "employee": {},
      "endDate": "2026-05-07T12:00:00.000Z",
      "entryMethod": "string",
      "frequency": "string",
      "id": 1,
      "isApproved": "string",
      "isExported": "string",
      "isLocked": "string",
      "rounding": "string",
      "roundTo": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "template": "string",
      "totalTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvingUser` | string |  |
| `closingDate` | date |  |
| `details` | array<object> |  |
| `employee` | object |  |
| `endDate` | date |  |
| `entryMethod` | string |  |
| `frequency` | string |  |
| `id` | number |  |
| `isApproved` | string |  |
| `isExported` | string |  |
| `isLocked` | string |  |
| `rounding` | string |  |
| `roundTo` | number |  |
| `startDate` | date |  |
| `status` | string |  |
| `template` | string |  |
| `totalTime` | number |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /singletimesheet` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-timesheet.md) for the provider-specific parameters and requirements.

