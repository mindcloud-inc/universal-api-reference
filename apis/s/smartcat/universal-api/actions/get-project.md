# Smartcat: Get Project

Retrieves project details from the Smartcat account.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Smartcat project ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "assignmentMode": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "customFields": {},
      "description": "string",
      "documents": [
        {}
      ],
      "externalTag": "string",
      "id": "string",
      "managers": [
        {}
      ],
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "sourceLanguage": "string",
      "sourceLanguageId": 1,
      "specializations": [
        {}
      ],
      "status": "string",
      "statusModificationDate": "2026-05-07T12:00:00.000Z",
      "targetLanguages": [
        "string"
      ],
      "vendors": [
        {}
      ],
      "workflowStages": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `assignmentMode` | string |  |
| `creationDate` | date |  |
| `customFields` | object |  |
| `description` | string |  |
| `documents` | array<object> |  |
| `externalTag` | string |  |
| `id` | string |  |
| `managers` | array<object> |  |
| `modificationDate` | date |  |
| `name` | string |  |
| `sourceLanguage` | string |  |
| `sourceLanguageId` | number |  |
| `specializations` | array<object> |  |
| `status` | string |  |
| `statusModificationDate` | date |  |
| `targetLanguages` | array<string> |  |
| `vendors` | array<object> |  |
| `workflowStages` | array<object> |  |

## Native endpoint

Through the native Smartcat API, this operation is `GET /api/integration/v1/project/:projectId` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

