# PredictLeads: List Company Job Openings

Retrieves job openings for a PredictLeads company.

```
POST https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/list-company-job-openings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PredictLeads `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/list-company-job-openings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyIdOrDomain": "stripe.com"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/list-company-job-openings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyIdOrDomain": "stripe.com"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyIdOrDomain` | string | yes | Company's ID or domain. Example: `stripe.com`. |
| `activeOnly` | boolean | no | Return only active job openings. |
| `categories` | string | no | Comma-separated job opening categories. Example: `engineering`. |
| `firstSeenAtFrom` | string | no | Include job openings first seen on or after this date. Example: `2024-01-01`. |
| `firstSeenAtUntil` | string | no | Include job openings first seen on or before this date. Example: `2024-12-31`. |
| `lastSeenAtFrom` | string | no | Include job openings last seen on or after this date. Example: `2024-01-01`. |
| `lastSeenAtUntil` | string | no | Include job openings last seen on or before this date. Example: `2024-12-31`. |
| `notClosed` | boolean | no | Exclude closed job openings. |
| `withDescriptionOnly` | boolean | no | Return only job openings that include a description. |
| `withLocationOnly` | boolean | no | Return only job openings that include a location. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PredictLeads API returns.

## Native endpoint

Through the native PredictLeads API, this operation is `GET /companies/:company_id_or_domain/job_openings` (base URL `https://predictleads.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-company-job-openings.md) for the provider-specific parameters and requirements.

