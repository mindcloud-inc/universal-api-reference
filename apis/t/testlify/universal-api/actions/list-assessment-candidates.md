# Testlify: List Assessment Candidates

Retrieves candidates for a specific Testlify assessment.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessment-candidates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessment-candidates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assessmentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessment-candidates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assessmentId": "string"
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
| `assessmentId` | string | yes | Assessment identifier. |
| `query` | string | no | Search query string. |
| `candidateStatus` | string | no | Filter by candidate status. |
| `candidateStage` | string | no | Filter by candidate stage. |
| `invitationType` | string | no | Filter by invitation type. |
| `grade` | string | no | Filter by grade. |
| `completedRange` | string | no | Filter by completion time range. |
| `invitedBy` | string | no | Filter by inviter. |
| `workspaceLabelTitle` | string | no | Filter by workspace label title. |
| `sortBy` | string | no | Column name to sort by. |
| `sortOrder` | string | no | Sort order. |
| `limit` | number | no | Number of items to return. |
| `skip` | number | no | Number of items to skip. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assessmentCandidateId": "string",
      "assessmentId": "string",
      "attemptIndex": 1,
      "avgScorePercentage": 1,
      "candidateId": "string",
      "candidateStage": "string",
      "candidateStatus": "string",
      "completedAt": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "grading": "string",
      "gradingColor": "string",
      "invitedAt": "string",
      "invitedBy": "string",
      "invitedVia": "string",
      "lastName": "Chen",
      "numberOfAttempts": 1,
      "totalQuestion": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assessmentCandidateId` | string |  |
| `assessmentId` | string |  |
| `attemptIndex` | number |  |
| `avgScorePercentage` | number |  |
| `candidateId` | string |  |
| `candidateStage` | string |  |
| `candidateStatus` | string |  |
| `completedAt` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `grading` | string |  |
| `gradingColor` | string |  |
| `invitedAt` | string |  |
| `invitedBy` | string |  |
| `invitedVia` | string |  |
| `lastName` | string |  |
| `numberOfAttempts` | number |  |
| `totalQuestion` | number |  |

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/assessment/:assessmentId/candidate` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assessment-candidates.md) for the provider-specific parameters and requirements.

