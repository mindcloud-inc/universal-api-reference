# IgniSign: Get Document



```
POST https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IgniSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | The IgniSign document ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_createdAt": "string",
      "_id": "string",
      "appEnv": "string",
      "appId": "string",
      "dataVisualizationAvailable": true,
      "description": "string",
      "label": "string",
      "signatureRequestId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_createdAt` | string | When the document was created. |
| `_id` | string | The document identifier. |
| `appEnv` | string | The application environment. |
| `appId` | string | The application identifier. |
| `dataVisualizationAvailable` | boolean | Whether visualized data is available. |
| `description` | string | The document description. |
| `label` | string | The document label. |
| `signatureRequestId` | string | The signature request identifier. |
| `status` | string | The document status. |

## Native endpoint

Through the native IgniSign API, this operation is `GET /v4/documents/:documentId` (base URL `https://api.ignisign.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document.md) for the provider-specific parameters and requirements.

