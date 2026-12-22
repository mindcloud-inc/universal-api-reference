# Google Drive: List Shared Drives

Retrieves shared drives from Google Drive.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/list-shared-drives/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/list-shared-drives/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/list-shared-drives/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Example: `drives(id,name),nextPageToken`. |
| `pageSize` | number | no | Example: `100`. |
| `q` | string | no | Example: `name contains 'Team'`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "kind": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `kind` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Google Drive API, this operation is `GET /drive/v3/drives` (base URL `https://www.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shared-drives.md) for the provider-specific parameters and requirements.

