# Docparser: Get Data Of One Document Including Children

Retrieves parsed data for one Docparser document including child parser results.

```
POST https://connect.mindcloud.co/v2/universal/apps/docparser/actions/get-data-of-one-document-including-children/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docparser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docparser/actions/get-data-of-one-document-including-children/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parserId": "tiumtyrcddpn",
    "documentId": "52d17ca7ac28434b11c5037127144251"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docparser/actions/get-data-of-one-document-including-children/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parserId": "tiumtyrcddpn",
      "documentId": "52d17ca7ac28434b11c5037127144251"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parserId` | string | yes | Use the parser ID returned by List Document Parsers. Example: `tiumtyrcddpn`. |
| `documentId` | string | yes | Use the document ID returned by a parsed-data action. Example: `52d17ca7ac28434b11c5037127144251`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Docparser API returns.

## Native endpoint

Through the native Docparser API, this operation is `GET /v1/results/:PARSER_ID/:DOCUMENT_ID` (base URL `https://api.docparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-of-one-document-including-children.md) for the provider-specific parameters and requirements.

