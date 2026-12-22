# Formstack: Get Submission Upload

Retrieves an uploaded file from a Formstack submission.

```
POST https://connect.mindcloud.co/v2/universal/apps/formstack/actions/get-submission-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formstack/actions/get-submission-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "submissionId": 1,
    "fieldId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formstack/actions/get-submission-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "submissionId": 1,
      "fieldId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submissionId` | number | yes | The unique identifier of the submission containing the upload. |
| `fieldId` | number | yes | The unique identifier of the field containing the uploaded file. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `index` | number | no | The zero-based index of the file when a field contains multiple uploads. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | number | Binary file bytes represented as an array of numeric byte values. |
| `type` | string | Raw response marker emitted by the runtime for binary download payloads. |

## Native endpoint

Through the native Formstack API, this operation is `GET /submissions/:submissionId/upload` (base URL `https://www.formstack.com/api/v2025`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submission-upload.md) for the provider-specific parameters and requirements.

