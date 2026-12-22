# SigningHub: Download Attachment

Downloads an attachment from SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/download-attachment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/download-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "attachmentId": 1,
    "documentId": 1,
    "packageId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/download-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "attachmentId": 1,
      "documentId": 1,
      "packageId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attachmentId` | number | yes | ID of the attachment to download. |
| `documentId` | number | yes | Document ID of the document whose attachment is downloaded. |
| `packageId` | number | yes | Package ID of the package to which the document belongs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |

## Native endpoint

Through the native SigningHub API, this operation is `GET /v4/packages/:packageId/documents/:documentId/attachments/:attachment_id` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-attachment.md) for the provider-specific parameters and requirements.

