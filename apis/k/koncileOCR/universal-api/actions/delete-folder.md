# Koncile OCR: Delete Folder



```
POST https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/delete-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Koncile OCR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/delete-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folder_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/delete-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folder_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folder_id` | number | yes | The folder identifier to delete. |
| `override` | boolean | no | Force deletion when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folder_id": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folder_id` | number | The deleted folder identifier. |
| `success` | boolean | Whether the delete request succeeded. |

## Native endpoint

Through the native Koncile OCR API, this operation is `DELETE /delete_folder` (base URL `https://api.koncile.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-folder.md) for the provider-specific parameters and requirements.

