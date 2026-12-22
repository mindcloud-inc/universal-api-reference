# Everbill: Get Document PDF

Retrieves a document PDF from Everbill.

```
POST https://connect.mindcloud.co/v2/universal/apps/everbill/actions/get-document-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Everbill `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everbill/actions/get-document-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "document_name": "Ava Chen",
    "document_number": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/everbill/actions/get-document-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "document_name": "Ava Chen",
      "document_number": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `document_name` | string | yes | Document type path segment, for example bills, offers, orders, or incoming_bills. |
| `document_number` | string | yes | Everbill document number. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Everbill API returns.

## Native endpoint

Through the native Everbill API, this operation is `GET /:document_name/get_pdf/:document_number` (base URL `https://api.everbill.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-pdf.md) for the provider-specific parameters and requirements.

