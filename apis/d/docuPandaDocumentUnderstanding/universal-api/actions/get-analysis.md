# DocuPanda - Document Understanding: Retrieve Analysis

Retrieves an analysis from DocuPanda.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/get-analysis/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPanda - Document Understanding `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/get-analysis/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "analysis_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/get-analysis/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "analysis_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `analysis_id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "analysisId": "string",
      "documentIds": [
        "string"
      ],
      "filename": "Ava Chen",
      "jobId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `analysisId` | string | Unique identifier of the analysis object. |
| `documentIds` | array<string> | List of document IDs that were analyzed. |
| `filename` | string | Name of the file that was analyzed, if there is only a single document. |
| `jobId` | string | Unique identifier of the job that created the analysis. |

## Native endpoint

Through the native DocuPanda - Document Understanding API, this operation is `GET /analysis/:analysis_id` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analysis.md) for the provider-specific parameters and requirements.

