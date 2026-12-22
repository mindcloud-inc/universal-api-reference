# BoloForms: Get Template Respondents

Retrieves respondents for a BoloForms template.

```
POST https://connect.mindcloud.co/v2/universal/apps/boloForms/actions/get-template-respondents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoloForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boloForms/actions/get-template-respondents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boloForms/actions/get-template-respondents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | Template ID to retrieve respondents for |
| `page` | number | no | Page number for pagination |
| `limit` | number | no | Number of respondents per page |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `respondentDocumentId` | string | no | Specific respondent ID to retrieve |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "finishedPdfUrl": "https://example.com",
      "history": [
        {}
      ],
      "ownerId": "string",
      "pdfLink": "https://example.com",
      "respondentDocumentId": "string",
      "signers": [
        {}
      ],
      "status": "string",
      "templateId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Creation timestamp for the respondent document. |
| `finishedPdfUrl` | string | Finished PDF URL when available. |
| `history` | array<object> | Activity history entries for the respondent document. |
| `ownerId` | string | Workspace owner ID for the respondent document. |
| `pdfLink` | string | PDF link for the respondent document. |
| `respondentDocumentId` | string | Respondent document ID returned for the template response. |
| `signers` | array<object> | Signer records for the respondent document. |
| `status` | string | Current respondent document status. |
| `templateId` | string | Template ID associated with the respondent document. |

## Native endpoint

Through the native BoloForms API, this operation is `GET /get-template-respondent` (base URL `https://sapi.boloforms.com/signature`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-respondents.md) for the provider-specific parameters and requirements.

