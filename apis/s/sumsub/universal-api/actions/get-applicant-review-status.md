# Sumsub: Get Applicant Review Status



```
POST https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/get-applicant-review-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumsub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/get-applicant-review-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "applicantId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/get-applicant-review-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "applicantId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `applicantId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attemptCnt": 1,
      "attemptId": "string",
      "createDate": "string",
      "levelAutoCheckMode": {},
      "levelName": "Ava Chen",
      "priority": 1,
      "reviewId": "string",
      "reviewStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attemptCnt` | number |  |
| `attemptId` | string |  |
| `createDate` | string |  |
| `levelAutoCheckMode` | object |  |
| `levelName` | string |  |
| `priority` | number |  |
| `reviewId` | string |  |
| `reviewStatus` | string |  |

## Native endpoint

Through the native Sumsub API, this operation is `GET /resources/applicants/:applicantId/status` (base URL `https://api.sumsub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-applicant-review-status.md) for the provider-specific parameters and requirements.

