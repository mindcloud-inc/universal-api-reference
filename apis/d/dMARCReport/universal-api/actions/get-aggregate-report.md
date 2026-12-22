# DMARC Report: Get Aggregate Report

Retrieves an aggregate report from DMARC Report.

```
POST https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-aggregate-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DMARC Report `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-aggregate-report/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-aggregate-report/run', {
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
| `id` | string | yes | Aggregate report identifier from the endpoint path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateBegin": "2026-05-07T12:00:00.000Z",
      "dateEnd": "2026-05-07T12:00:00.000Z",
      "domainPolicy": "string",
      "email": "ava@example.com",
      "id": 1,
      "orgName": "Ava Chen",
      "policyDomain": "string",
      "recordsCount": 1,
      "reportId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateBegin` | date | Report date range start. |
| `dateEnd` | date | Report date range end. |
| `domainPolicy` | string | Published domain policy. |
| `email` | string | Reporter email. |
| `id` | number | Aggregate report identifier. |
| `orgName` | string | Reporting organization name. |
| `policyDomain` | string | Policy domain. |
| `recordsCount` | number | Number of aggregate records when provided. |
| `reportId` | string | Provider report identifier. |

## Native endpoint

Through the native DMARC Report API, this operation is `GET /accounts/:accountId/domains/:domainId/agg_reports/:id.json` (base URL `https://api.dmarcreport.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-aggregate-report.md) for the provider-specific parameters and requirements.

