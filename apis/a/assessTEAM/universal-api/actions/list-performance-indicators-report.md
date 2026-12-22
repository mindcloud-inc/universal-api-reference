# AssessTEAM: List Performance Indicators Report

Retrieves the performance indicators report from AssessTEAM.

```
POST https://connect.mindcloud.co/v2/universal/apps/assessTEAM/actions/list-performance-indicators-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AssessTEAM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assessTEAM/actions/list-performance-indicators-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "string",
    "toDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assessTEAM/actions/list-performance-indicators-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDate": "string",
      "toDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDate` | string | yes | From month of the date range, for example Jan-2026. |
| `toDate` | string | yes | To month of the date range, for example Apr-2026. |
| `resultAreaName` | string | no | Result area name, for example Engineering. |
| `display` | string | no | Display mode, 1 for scores by evaluation or 2 for average scores by peer level. Default: `1`. |
| `projectName` | string | no | Project name, for example Acme web site. |
| `teamName` | string | no | Team name, for example Testing team. |
| `personName` | string | no | Person name, for example Jon doe. |
| `peer` | boolean | no | Include evaluations from peer reviews. |
| `upward` | boolean | no | Include evaluations from upward reviews. |
| `self` | boolean | no | Include evaluations from self reviews. Default: `true`. |
| `downward` | boolean | no | Include evaluations from downward reviews. |
| `customer` | boolean | no | Include customer satisfaction evaluations. |
| `undefinedLevel` | boolean | no | Include undefined evaluation levels. |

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

Through the native AssessTEAM API, this operation is `GET /reports/performanceindicators` (base URL `https://restapi.assessteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-performance-indicators-report.md) for the provider-specific parameters and requirements.

