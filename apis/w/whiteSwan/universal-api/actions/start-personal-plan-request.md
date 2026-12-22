# White Swan: Start Personal Plan Request

Starts a personal plan request in White Swan.

```
POST https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/start-personal-plan-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a White Swan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/start-personal-plan-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/start-personal-plan-request/run', {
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
| `name` | string | no | Applicant full name. |
| `email` | string | no | Applicant email address. |
| `phone` | string | no | Applicant phone number. |
| `policyType` | string | no | Requested policy type. |
| `mainGoal` | string | no | Primary plan goal. |
| `residentState` | string | no | Applicant resident state. |
| `deathBenefit` | number | no | Requested death benefit. |
| `paymentSchedule` | string | no | Preferred payment schedule. |
| `paidUpPeriod` | string | no | Paid-up period for permanent policy requests. |
| `termDuration` | string | no | Requested term duration. |
| `premiumBudget` | number | no | Monthly or scheduled premium budget. |
| `gender` | string | no | Applicant gender. |
| `healthRating` | string | no | Underwriting health rating. |
| `dateOfBirth` | string | no | Applicant date of birth in White Swan format. |
| `tobacco` | boolean | no | Whether the applicant uses tobacco. |
| `marijuana` | boolean | no | Whether the applicant uses marijuana. |
| `heightFeet` | number | no | Applicant height in feet. |
| `heightInches` | number | no | Applicant remaining height in inches. |
| `weightPounds` | number | no | Applicant weight in pounds. |
| `convertability` | boolean | no | Whether the term should be convertible. |
| `associatedPerson` | string | no | White Swan user email to associate with the request. |
| `requestComment` | string | no | Internal comment to attach to the request. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native White Swan API returns.

## Native endpoint

Through the native White Swan API, this operation is `POST /new_request` (base URL `https://app.whiteswan.io/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-personal-plan-request.md) for the provider-specific parameters and requirements.

