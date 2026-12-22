# Testlify: Get Assessment

Retrieves a specific assessment from Testlify by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/get-assessment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/get-assessment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assessmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/get-assessment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assessmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assessmentId` | string | yes | Assessment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assessmentId": "string",
      "assessmentStatus": "string",
      "assessmentTitle": "string",
      "defaultLanguage": "string",
      "isArchived": true,
      "jobRoleId": "string",
      "name": "Ava Chen",
      "numberOfAttempts": 1,
      "orgId": "string",
      "recipientForNotification": [
        "string"
      ],
      "supportedLanguages": [
        "string"
      ],
      "totalCandidateCount": 1,
      "totalTestLibrary": 1,
      "totalTime": 1,
      "userId": "string",
      "workspaceUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assessmentId` | string |  |
| `assessmentStatus` | string |  |
| `assessmentTitle` | string |  |
| `defaultLanguage` | string |  |
| `isArchived` | boolean |  |
| `jobRoleId` | string |  |
| `name` | string |  |
| `numberOfAttempts` | number |  |
| `orgId` | string |  |
| `recipientForNotification` | array<string> |  |
| `supportedLanguages` | array<string> |  |
| `totalCandidateCount` | number |  |
| `totalTestLibrary` | number |  |
| `totalTime` | number |  |
| `userId` | string |  |
| `workspaceUrl` | string |  |

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/assessment/:assessmentId` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-assessment.md) for the provider-specific parameters and requirements.

