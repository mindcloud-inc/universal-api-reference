# vPlan: Get Attachment

Retrieves attachment details from vPlan for a collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/get-attachment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a vPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/get-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "attachmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/get-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "attachmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes |  |
| `attachmentId` | string | yes | Attachment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bytes": 1,
      "card_id": "string",
      "checksum": "string",
      "collection_id": "string",
      "created_at": "string",
      "deleted_at": "string",
      "external_ref": "string",
      "file": "string",
      "filename": "Ava Chen",
      "id": "string",
      "signature": "string",
      "thumbnail": "string",
      "thumbnail_bytes": 1,
      "thumbnail_checksum": "string",
      "thumbnail_signature": "string",
      "thumbnail_type": "string",
      "type": "string",
      "updated_at": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bytes` | number | Attachment size in bytes. |
| `card_id` | string | Attached card identifier when present. |
| `checksum` | string | File checksum. |
| `collection_id` | string | Collection identifier. |
| `created_at` | string | Creation timestamp. |
| `deleted_at` | string | Deletion timestamp. |
| `external_ref` | string | External reference. |
| `file` | string | Attachment URL. |
| `filename` | string | Attachment filename. |
| `id` | string | Attachment identifier. |
| `signature` | string | File signature. |
| `thumbnail` | string | Thumbnail URL. |
| `thumbnail_bytes` | number | Thumbnail size in bytes. |
| `thumbnail_checksum` | string | Thumbnail checksum. |
| `thumbnail_signature` | string | Thumbnail signature. |
| `thumbnail_type` | string | Thumbnail storage type. |
| `type` | string | Normalized attachment type. |
| `updated_at` | string | Last update timestamp. |
| `user_id` | string | User who created the attachment. |

## Native endpoint

Through the native vPlan API, this operation is `GET /collection/[:collection_id]/attachment/[:attachment_id]` (base URL `https://api.vplan.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-attachment.md) for the provider-specific parameters and requirements.

