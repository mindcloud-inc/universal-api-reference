# Docparser: Get Sorted Data Of Multiple Documents

Retrieves sorted parsed data for multiple Docparser documents.

```
POST https://connect.mindcloud.co/v2/universal/apps/docparser/actions/get-sorted-data-of-multiple-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docparser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docparser/actions/get-sorted-data-of-multiple-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parserId": "tiumtyrcddpn",
    "sortBy": "uploaded_at"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docparser/actions/get-sorted-data-of-multiple-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parserId": "tiumtyrcddpn",
      "sortBy": "uploaded_at"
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
| `sortBy` | string | yes | Choose the field Docparser should sort by. Example: `uploaded_at`. |
| `sortOrder` | string | no | Choose whether Docparser sorts ascending or descending. One of: `0`, `1`. Example: `desc`. |
| `limit` | number | no | Maximum number of parsed documents to return. Example: `10`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeProcessingQueue` | boolean | no | Include documents that are still waiting in the processing queue. Example: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Docparser API returns.

## Native endpoint

Through the native Docparser API, this operation is `GET /v1/results/:PARSER_ID` (base URL `https://api.docparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sorted-data-of-multiple-documents.md) for the provider-specific parameters and requirements.

