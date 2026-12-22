# Joiin: Run Custom Report

Retrieves a custom report from Joiin.

```
POST https://connect.mindcloud.co/v2/universal/apps/joiin/actions/run-custom-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Joiin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joiin/actions/run-custom-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customReportId": "string",
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z",
    "currency": "string",
    "companies[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joiin/actions/run-custom-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customReportId": "string",
      "startDate": "2026-05-07T12:00:00.000Z",
      "endDate": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "companies[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customReportId` | string | yes | The Joiin custom report identifier to run. |
| `startDate` | date | yes | The report start date in YYYY-MM format. |
| `endDate` | date | yes | The report end date in YYYY-MM format. |
| `currency` | string | yes | The report currency code, for example USD. |
| `companies[]` | array<string> | yes | A list of company IDs or company names to include in the report. |
| `eliminationSet` | string | no | The elimination set to use for the report. |
| `eliminationType` | string | no | How Joiin should apply eliminations for the report. |
| `budget` | boolean | no | Whether to include budget data in the report. |
| `displayOptions` | object | no | Display options for the report response. |
| `breakdown` | string | no | The period breakdown to use for the report. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companies": [
        {}
      ],
      "currency": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "headers": [
        {}
      ],
      "sections": [
        {}
      ],
      "startDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companies` | array<object> |  |
| `currency` | string |  |
| `endDate` | date |  |
| `headers` | array<object> |  |
| `sections` | array<object> |  |
| `startDate` | date |  |

## Native endpoint

Through the native Joiin API, this operation is `POST /v1/report/custom-report` (base URL `https://app-api.joiin.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-custom-report.md) for the provider-specific parameters and requirements.

