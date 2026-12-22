# DocuPanda - Document Understanding: Update a Workflow

Updates an existing workflow in DocuPanda.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/update-workflow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPanda - Document Understanding `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/update-workflow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflow_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/update-workflow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflow_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `classifyStandardizeStep` | object | no |  |
| `splitClassifyStandardizeStep` | object | no |  |
| `splitStandardizeStep` | object | no |  |
| `standardizeReviewStep` | object | no |  |
| `standardizeStep` | object | no |  |
| `workflow_id` | string | yes |  |
| `workflowName` | string | no | Optionally name your workflow |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the workflow was successfully created |
| `workflowId` | string | The id of the workflow that was created. Call POST `/document` with this workflowId to run it |

## Native endpoint

Through the native DocuPanda - Document Understanding API, this operation is `POST /workflow/:workflow_id/update` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workflow.md) for the provider-specific parameters and requirements.

