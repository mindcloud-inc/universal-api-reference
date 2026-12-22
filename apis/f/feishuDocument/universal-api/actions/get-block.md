# Feishu Document: Get Block

Retrieves a specific block from a Feishu document.

```
POST https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-block/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feishu Document `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-block/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blockId": "string",
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-block/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blockId": "string",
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
| `blockId` | string | yes | The unique block id within the document. |
| `documentId` | string | yes | The unique document token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "block": {
          "block_id": "string",
          "block_type": 1,
          "parent_id": "string"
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
| `data.block.block_id` | string | Block id. |
| `data.block.block_type` | number | Block type code. |
| `data.block.parent_id` | string | Parent block id. |
| `msg` | string | Provider status message. |

## Native endpoint

Through the native Feishu Document API, this operation is `GET /open-apis/docx/v1/documents/:document_id/blocks/:block_id` (base URL `https://open.larksuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-block.md) for the provider-specific parameters and requirements.

