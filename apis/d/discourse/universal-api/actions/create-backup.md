# Discourse: Create Backup

Creates a new backup in Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/create-backup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/create-backup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "with_uploads": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/create-backup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "with_uploads": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `with_uploads` | boolean | yes | Whether to include uploads in the backup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | string |  |

## Native endpoint

Through the native Discourse API, this operation is `POST /admin/backups.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-backup.md) for the provider-specific parameters and requirements.

