# DMARC Report: Get Forensic Report

Retrieves a forensic report from DMARC Report.

```
POST https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-forensic-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DMARC Report `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-forensic-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "domainId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-forensic-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "domainId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | DMARC Report account identifier from the endpoint path. |
| `domainId` | string | yes | Domain identifier from the endpoint path. |
| `id` | string | yes | Forensic report identifier from the endpoint path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "arrivalDate": "2026-05-07T12:00:00.000Z",
      "deliveryResult": "string",
      "domainId": 1,
      "feedbackType": "string",
      "fromAddress": "string",
      "id": 1,
      "ipAddress": {},
      "messageId": "string",
      "reportedDomain": "string",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `arrivalDate` | date | Message arrival date. |
| `deliveryResult` | string | Delivery result. |
| `domainId` | number | Domain identifier. |
| `feedbackType` | string | Feedback type. |
| `fromAddress` | string | Sender address. |
| `id` | number | Forensic report identifier. |
| `ipAddress` | object | IP address details for the report. |
| `messageId` | string | Message identifier. |
| `reportedDomain` | string | Reported domain. |
| `subject` | string | Message subject. |

## Native endpoint

Through the native DMARC Report API, this operation is `GET /accounts/:accountId/domains/:domainId/forensic_reports/:id.json` (base URL `https://api.dmarcreport.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-forensic-report.md) for the provider-specific parameters and requirements.

