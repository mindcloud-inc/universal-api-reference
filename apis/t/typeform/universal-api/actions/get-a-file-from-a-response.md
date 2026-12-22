# Typeform: Get a File from a Response



```
POST https://connect.mindcloud.co/v2/universal/apps/typeform/actions/get-a-file-from-a-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/get-a-file-from-a-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fieldId": "string",
    "filename": "Ava Chen",
    "formId": "string",
    "responseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeform/actions/get-a-file-from-a-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fieldId": "string",
      "filename": "Ava Chen",
      "formId": "string",
      "responseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fieldId` | string | yes | Typeform field identifier. |
| `filename` | string | yes | Uploaded file name. |
| `formId` | string | yes | Typeform form identifier. |
| `inline` | boolean | no | Return file inline instead of attachment. |
| `responseId` | string | yes | Typeform response identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Binary download response for the requested file from a response. |

## Native endpoint

Through the native Typeform API, this operation is `GET /forms/:formId/responses/:responseId/fields/:fieldId/files/:filename` (base URL `https://api.typeform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-file-from-a-response.md) for the provider-specific parameters and requirements.

