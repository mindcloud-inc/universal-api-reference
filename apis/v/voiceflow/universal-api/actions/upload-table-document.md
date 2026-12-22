# Voiceflow: Upload Table Document

Uploads a table document to Voiceflow's knowledge base.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/upload-table-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voiceflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/upload-table-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/upload-table-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | object | yes | Table upload payload including the table name, items, schema, and optional folder ID. Example: `[object Object]`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `overwrite` | boolean | no | Overwrite an existing table with the same name. |
| `markdownConversion` | boolean | no | Convert HTML to markdown before chunking. |
| `llmBasedChunks` | boolean | no | Use LLM-based chunking. |
| `llmGeneratedQ` | boolean | no | Prepend LLM-generated retrieval questions to chunks. |
| `llmContentSummarization` | boolean | no | Summarize content with an LLM before indexing. |
| `llmPrependContext` | boolean | no | Prepend LLM-generated chunk context. |
| `llmVision` | boolean | no | Use vision support when extracting document content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Uploaded table document payload. |

## Native endpoint

Through the native Voiceflow API, this operation is `POST https://realtime-api.voiceflow.com/v1alpha1/public/knowledge-base/document/upload/table` (base URL `https://general-runtime.voiceflow.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-table-document.md) for the provider-specific parameters and requirements.

