# SureContact: Get Reports Overview

Retrieves high-level reporting metrics from SureContact.

```
POST https://connect.mindcloud.co/v2/universal/apps/sureContact/actions/get-reports-overview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SureContact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureContact/actions/get-reports-overview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sureContact/actions/get-reports-overview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `compareEndDate` | string | no |  |
| `compareStartDate` | string | no |  |
| `compareWith` | string | no |  |
| `dateRange` | string | no |  |
| `endDate` | string | no |  |
| `groupBy` | string | no |  |
| `startDate` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comparison_period": {},
      "contacts": {},
      "emails": {},
      "engagement": {},
      "period": {},
      "revenue": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comparison_period` | object |  |
| `contacts` | object |  |
| `emails` | object |  |
| `engagement` | object |  |
| `period` | object |  |
| `revenue` | object |  |

## Native endpoint

Through the native SureContact API, this operation is `GET api/v1/public/reports/overview` (base URL `https://api.surecontact.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reports-overview.md) for the provider-specific parameters and requirements.

