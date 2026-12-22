# GSA Public Comment: Get Document

Retrieves a specific document from GSA Public Comment.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/get-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Public Comment `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/get-document/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/get-document/run', {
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
| `documentId` | string | yes | ID of the document to return. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include` | string | no | Use attachments to include attachments in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "attributes": {
          "agencyId": "string",
          "commentEndDate": "2026-05-07T12:00:00.000Z",
          "commentStartDate": "2026-05-07T12:00:00.000Z",
          "docketId": "string",
          "documentType": "string",
          "fileFormats": [
            {}
          ],
          "frDocNum": "string",
          "objectId": "string",
          "openForComment": true,
          "postedDate": "2026-05-07T12:00:00.000Z",
          "subtype": "string",
          "title": "string",
          "topics": [
            "string"
          ],
          "withinCommentPeriod": true
        },
        "id": "string",
        "links": {
          "self": "https://example.com"
        },
        "relationships": {
          "attachments": {
            "links": {
              "related": "https://example.com"
            }
          }
        },
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Document resource. |
| `data.attributes.agencyId` | string |  |
| `data.attributes.commentEndDate` | date |  |
| `data.attributes.commentStartDate` | date |  |
| `data.attributes.docketId` | string |  |
| `data.attributes.documentType` | string |  |
| `data.attributes.fileFormats` | array<object> |  |
| `data.attributes.frDocNum` | string |  |
| `data.attributes.objectId` | string |  |
| `data.attributes.openForComment` | boolean |  |
| `data.attributes.postedDate` | date |  |
| `data.attributes.subtype` | string |  |
| `data.attributes.title` | string |  |
| `data.attributes.topics` | array<string> |  |
| `data.attributes.withinCommentPeriod` | boolean |  |
| `data.id` | string | Document ID. |
| `data.links.self` | string |  |
| `data.relationships.attachments.links.related` | string |  |
| `data.type` | string |  |

## Native endpoint

Through the native GSA Public Comment API, this operation is `GET /documents/:documentId` (base URL `https://api.regulations.gov/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document.md) for the provider-specific parameters and requirements.

