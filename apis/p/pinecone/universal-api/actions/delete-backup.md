# Pinecone: Delete Backup

Deletes a backup from Pinecone.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/delete-backup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/delete-backup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "backupId": "bbe4c309-c63e-4770-8550-b18ee77b87bd"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/delete-backup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "backupId": "bbe4c309-c63e-4770-8550-b18ee77b87bd"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `backupId` | string | yes | The ID of the backup to delete. Example: `bbe4c309-c63e-4770-8550-b18ee77b87bd`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pinecone API returns.

## Native endpoint

Through the native Pinecone API, this operation is `DELETE /backups/:backup_id` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-backup.md) for the provider-specific parameters and requirements.

