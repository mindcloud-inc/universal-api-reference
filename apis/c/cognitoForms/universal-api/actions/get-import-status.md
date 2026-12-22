# Cognito Forms: Get Import Status



```
POST https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/get-import-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cognito Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/get-import-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "importId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/get-import-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "importId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes |  |
| `importId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorMessage": "string",
      "id": "string",
      "importLink": "https://example.com",
      "status": "string",
      "successfulEntries": 1,
      "totalEntries": 1,
      "unsuccessfulEntries": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorMessage` | string | Error message when the import fails. |
| `id` | string | Import job ID. |
| `importLink` | string | Link to the annotated import results. |
| `status` | string | Current import status. |
| `successfulEntries` | number | Number of successfully imported entries. |
| `totalEntries` | number | Total number of entries in the import. |
| `unsuccessfulEntries` | number | Number of entries that failed to import. |

## Native endpoint

Through the native Cognito Forms API, this operation is `GET /forms/:formId/import-status/:importId` (base URL `https://www.cognitoforms.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-import-status.md) for the provider-specific parameters and requirements.

