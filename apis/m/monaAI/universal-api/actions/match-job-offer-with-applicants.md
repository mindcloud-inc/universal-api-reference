# Mona AI: Match Job Offer With Applicants

Matches a job offer with applicants in Mona AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/match-job-offer-with-applicants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/match-job-offer-with-applicants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "applicantObjects[]": [
      {}
    ],
    "jobOfferObject": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/match-job-offer-with-applicants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "applicantObjects[]": [{}],
      "jobOfferObject": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `applicantObjects[]` | array<object> | yes | Applicant objects to match against the job offer. |
| `brandingInfo` | object | no | Optional branding information object. |
| `businessName` | string | no | Business name used for matching context. |
| `cvData` | string | no | CV data used for matching. |
| `jobOfferObject` | object | yes | Job offer object to match against multiple applicants. |
| `logs[]` | array<object> | no | Optional matching logs array. |
| `profileType` | string | no | Profile type used for matching context. |
| `profileURL` | string | no | Profile URL used for matching context. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Mona AI API returns.

## Native endpoint

Through the native Mona AI API, this operation is `POST /matching/jobOfferWithMultipleApplicants` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/match-job-offer-with-applicants.md) for the provider-specific parameters and requirements.

