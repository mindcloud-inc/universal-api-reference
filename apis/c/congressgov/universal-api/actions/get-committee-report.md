# Congress.gov: Get Committee Report

Retrieves a committee report from Congress.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-committee-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Congress.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-committee-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "congress": "118",
    "reportType": "hrpt",
    "reportNumber": "617"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-committee-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "congress": "118",
      "reportType": "hrpt",
      "reportNumber": "617"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `congress` | number | yes | The congress number. For example, 118. Example: `118`. |
| `reportType` | string | yes | The committee report type. Values include hrpt, srpt, or erpt. Example: `hrpt`. |
| `reportNumber` | number | yes | The committee report's assigned number. For example, 617. Example: `617`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "committeeReports": [
        {}
      ],
      "request": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `committeeReports` | array<object> |  |
| `request` | object |  |

## Native endpoint

Through the native Congress.gov API, this operation is `GET /committee-report/:congress/:reportType/:reportNumber` (base URL `https://api.congress.gov/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-committee-report.md) for the provider-specific parameters and requirements.

