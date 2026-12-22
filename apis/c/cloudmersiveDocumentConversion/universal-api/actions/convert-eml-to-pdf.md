# Cloudmersive Document Conversion: Convert Email EML to PDF

Converts an email EML file to PDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-eml-to-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Document Conversion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-eml-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inputFile": "RnJvbTogU2VuZGVyIDxzZW5kZXJAZXhhbXBsZS5jb20+DQpUbzogUmVjaXBpZW50IDxyZWNpcGllbnRAZXhhbXBsZS5jb20+DQpEYXRlOiBUdWUsIDA1IE1heSAyMDI2IDEyOjAwOjAwICswMDAwDQpTdWJqZWN0OiBDbG91ZG1lcnNpdmUgU2FtcGxlDQpNZXNzYWdlLUlEOiA8c2FtcGxlLTIwMjYwNTA1QGV4YW1wbGUuY29tPg0KTUlNRS1WZXJzaW9uOiAxLjANCkNvbnRlbnQtVHlwZTogdGV4dC9wbGFpbjsgY2hhcnNldD0idXRmLTgiDQpDb250ZW50LVRyYW5zZmVyLUVuY29kaW5nOiA3Yml0DQoNCkNsb3VkbWVyc2l2ZSBzYW1wbGUgZW1haWwgYm9keS4NCg=="
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-eml-to-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inputFile": "RnJvbTogU2VuZGVyIDxzZW5kZXJAZXhhbXBsZS5jb20+DQpUbzogUmVjaXBpZW50IDxyZWNpcGllbnRAZXhhbXBsZS5jb20+DQpEYXRlOiBUdWUsIDA1IE1heSAyMDI2IDEyOjAwOjAwICswMDAwDQpTdWJqZWN0OiBDbG91ZG1lcnNpdmUgU2FtcGxlDQpNZXNzYWdlLUlEOiA8c2FtcGxlLTIwMjYwNTA1QGV4YW1wbGUuY29tPg0KTUlNRS1WZXJzaW9uOiAxLjANCkNvbnRlbnQtVHlwZTogdGV4dC9wbGFpbjsgY2hhcnNldD0idXRmLTgiDQpDb250ZW50LVRyYW5zZmVyLUVuY29kaW5nOiA3Yml0DQoNCkNsb3VkbWVyc2l2ZSBzYW1wbGUgZW1haWwgYm9keS4NCg=="
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inputFile` | file | yes | Input EML email file to convert to PDF. Default: `RnJvbTogU2VuZGVyIDxzZW5kZXJAZXhhbXBsZS5jb20+DQpUbzogUmVjaXBpZW50IDxyZWNpcGllbnRAZXhhbXBsZS5jb20+DQpEYXRlOiBUdWUsIDA1IE1heSAyMDI2IDEyOjAwOjAwICswMDAwDQpTdWJqZWN0OiBDbG91ZG1lcnNpdmUgU2FtcGxlDQpNZXNzYWdlLUlEOiA8c2FtcGxlLTIwMjYwNTA1QGV4YW1wbGUuY29tPg0KTUlNRS1WZXJzaW9uOiAxLjANCkNvbnRlbnQtVHlwZTogdGV4dC9wbGFpbjsgY2hhcnNldD0idXRmLTgiDQpDb250ZW50LVRyYW5zZmVyLUVuY29kaW5nOiA3Yml0DQoNCkNsb3VkbWVyc2l2ZSBzYW1wbGUgZW1haWwgYm9keS4NCg==`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "outputFile": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `outputFile` | string | Converted PDF file content returned by Cloudmersive. |

## Native endpoint

Through the native Cloudmersive Document Conversion API, this operation is `POST /convert/eml/to/pdf` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-eml-to-pdf.md) for the provider-specific parameters and requirements.

