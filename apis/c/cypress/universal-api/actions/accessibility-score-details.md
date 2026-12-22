# Cypress: Accessibility Score Details

Retrieves accessibility score details from Cypress Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/cypress/actions/accessibility-score-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cypress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cypress/actions/accessibility-score-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cypress/actions/accessibility-score-details/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accessibilityScore": 1,
      "ciBuildId": "string",
      "commitAuthorName": "Ava Chen",
      "commitBranch": "string",
      "createdAt": "string",
      "projectName": "Ava Chen",
      "runNumber": 1,
      "runTags": [
        "string"
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessibilityScore` | number | Accessibility score for the run. |
| `ciBuildId` | string | CI build identifier returned by Cypress. |
| `commitAuthorName` | string | Commit author name returned by Cypress. |
| `commitBranch` | string | Commit branch returned by Cypress. |
| `createdAt` | string | Timestamp when the run was created. |
| `projectName` | string | Cypress project name returned by the report. |
| `runNumber` | number | Run number returned by Cypress. |
| `runTags` | array<string> | Run tags returned by Cypress. |
| `status` | string | Run status returned by Cypress. |

## Native endpoint

Through the native Cypress API, this operation is `GET /` (base URL `https://cloud.cypress.io/enterprise-reporting/report`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/accessibility-score-details.md) for the provider-specific parameters and requirements.

