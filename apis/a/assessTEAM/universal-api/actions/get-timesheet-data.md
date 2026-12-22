# AssessTEAM: Get Timesheet Data

Retrieves recorded timesheet data from AssessTEAM.

```
POST https://connect.mindcloud.co/v2/universal/apps/assessTEAM/actions/get-timesheet-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AssessTEAM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assessTEAM/actions/get-timesheet-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "month": "string",
    "personCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assessTEAM/actions/get-timesheet-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "month": "string",
      "personCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `month` | string | yes | Month, for example Apr-2026. |
| `personCode` | string | yes | Unique person code, for example 1001. |
| `projectName` | string | no | Project name to narrow the result. |
| `date` | string | no | Date for day mode, for example 5-Mar-2025. |
| `dayWiseTimesheet` | boolean | no | Show day-wise timesheet data when true. |
| `projectWiseTimesheet` | boolean | no | Show project-wise timesheet data with comments when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string",
      "personID": 1,
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `message` | string |  |
| `personID` | number |  |
| `statusCode` | number |  |

## Native endpoint

Through the native AssessTEAM API, this operation is `GET /timesheet/gettimesheetdata` (base URL `https://restapi.assessteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-timesheet-data.md) for the provider-specific parameters and requirements.

