# GSA Public Comment: Get Comment

Retrieves a specific comment from GSA Public Comment.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/get-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Public Comment `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/get-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "commentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/get-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "commentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `commentId` | string | yes | ID of the comment to return. |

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
          "comment": "string",
          "commentOn": "string",
          "commentOnDocumentId": "string",
          "docketId": "string",
          "documentType": "string",
          "objectId": "string",
          "postedDate": "2026-05-07T12:00:00.000Z",
          "receiveDate": "2026-05-07T12:00:00.000Z",
          "subtype": "string",
          "title": "string",
          "trackingNbr": "string",
          "withdrawn": true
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
| `data` | object | Comment resource. |
| `data.attributes.agencyId` | string |  |
| `data.attributes.comment` | string |  |
| `data.attributes.commentOn` | string |  |
| `data.attributes.commentOnDocumentId` | string |  |
| `data.attributes.docketId` | string |  |
| `data.attributes.documentType` | string |  |
| `data.attributes.objectId` | string |  |
| `data.attributes.postedDate` | date |  |
| `data.attributes.receiveDate` | date |  |
| `data.attributes.subtype` | string |  |
| `data.attributes.title` | string |  |
| `data.attributes.trackingNbr` | string |  |
| `data.attributes.withdrawn` | boolean |  |
| `data.id` | string | Comment ID. |
| `data.links.self` | string |  |
| `data.relationships.attachments.links.related` | string |  |
| `data.type` | string |  |

## Native endpoint

Through the native GSA Public Comment API, this operation is `GET /comments/:commentId` (base URL `https://api.regulations.gov/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-comment.md) for the provider-specific parameters and requirements.

