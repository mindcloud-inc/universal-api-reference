# Feishu Document: Get Document

Retrieves document details from Feishu Docs.

```
POST https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feishu Document `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-document/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-document/run', {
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
| `documentId` | string | yes | The unique document token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "document": {
          "display_setting": {
            "show_authors": true,
            "show_comment_count": true
          },
          "document_id": "string",
          "revision_id": 1,
          "title": "string"
        }
      },
      "msg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Provider error code. Zero means success. |
| `data.document.display_setting.show_authors` | boolean | Whether author display is enabled. |
| `data.document.display_setting.show_comment_count` | boolean | Whether comment count display is enabled. |
| `data.document.document_id` | string | Document token. |
| `data.document.revision_id` | number | Current document revision id. |
| `data.document.title` | string | Document title. |
| `msg` | string | Provider status message. |

## Native endpoint

Through the native Feishu Document API, this operation is `GET /open-apis/docx/v1/documents/:document_id` (base URL `https://open.larksuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document.md) for the provider-specific parameters and requirements.

