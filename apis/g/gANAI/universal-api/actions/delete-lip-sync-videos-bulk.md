# GAN.AI: Delete LipSync Videos Bulk

Deletes lip-sync videos in bulk from GAN.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/delete-lip-sync-videos-bulk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GAN.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/delete-lip-sync-videos-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inferenceIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/delete-lip-sync-videos-bulk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inferenceIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inferenceIds[]` | array<string> | yes | List of Lip Sync inference IDs to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deletedCount": 1,
      "deletedIds": [
        "string"
      ],
      "failedCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deletedCount` | number |  |
| `deletedIds[]` | string |  |
| `failedCount` | number |  |

## Native endpoint

Through the native GAN.AI API, this operation is `DELETE /v1/lipsync/bulk_delete_lipsyncs` (base URL `https://os.gan.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-lip-sync-videos-bulk.md) for the provider-specific parameters and requirements.

