# Fatture in Cloud: Delete Received Document

Deletes an existing received document from Fatture in Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/fattureInCloud/actions/delete-received-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fatture in Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fattureInCloud/actions/delete-received-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1,
    "documentId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fattureInCloud/actions/delete-received-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1,
      "documentId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes | The ID of the company. |
| `documentId` | number | yes | The ID of the document. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Fatture in Cloud API returns.

## Native endpoint

Through the native Fatture in Cloud API, this operation is `DELETE /c/:company_id/received_documents/:document_id` (base URL `https://api-v2.fattureincloud.it`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-received-document.md) for the provider-specific parameters and requirements.

