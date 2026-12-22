# Pinecone: Create Index From Backup

Creates a Pinecone index from a backup.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/create-index-from-backup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/create-index-from-backup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "backupId": "d77b28af-b2ba-4d99-834b-5ae618fa7259",
    "name": "mc-stage3-restored-index"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/create-index-from-backup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "backupId": "d77b28af-b2ba-4d99-834b-5ae618fa7259",
      "name": "mc-stage3-restored-index"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `backupId` | string | yes | The ID of the backup to create an index from. Example: `d77b28af-b2ba-4d99-834b-5ae618fa7259`. |
| `name` | string | yes | The name of the index to create from the backup. Example: `mc-stage3-restored-index`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "indexId": "string",
      "restoreJobId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `indexId` | string |  |
| `restoreJobId` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `POST /backups/:backup_id/create-index` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-index-from-backup.md) for the provider-specific parameters and requirements.

