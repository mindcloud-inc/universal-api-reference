# Document AI: Enforce Document Policies

Evaluates a document against policies in Document AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/enforce-document-policies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/enforce-document-policies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "InputFile": "string",
    "Rules[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/enforce-document-policies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "InputFile": "string",
      "Rules[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `InputFile` | string | yes | Base64-encoded document content to check against policy rules. |
| `Rules[]` | array<object> | yes | Policy rules to evaluate against the document. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `RecognitionMode` | string | no | OCR recognition mode. Default: `Advanced`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cleanResult": true,
      "riskScore": 1,
      "ruleViolations": [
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
| `cleanResult` | boolean | Whether the document passed all policy checks. |
| `riskScore` | number | Overall policy risk score. |
| `ruleViolations` | array<object> | Policy rule violations found in the document. |

## Native endpoint

Through the native Document AI API, this operation is `POST /document-ai/document/analyze/enforce-policy` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enforce-document-policies.md) for the provider-specific parameters and requirements.

