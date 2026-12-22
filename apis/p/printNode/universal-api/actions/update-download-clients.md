# PrintNode: Update Download Clients

Updates specific client downloads in PrintNode.

```
POST https://connect.mindcloud.co/v2/universal/apps/printNode/actions/update-download-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrintNode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printNode/actions/update-download-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "downloadSet": "string",
    "enabled": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printNode/actions/update-download-clients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "downloadSet": "string",
      "enabled": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `downloadSet` | string | yes | Comma-separated PrintNode download client IDs. |
| `enabled` | boolean | yes | Set to true to enable the selected download clients or false to disable them. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "edition": "string",
      "enabled": true,
      "filename": "Ava Chen",
      "filesize": 1,
      "id": 1,
      "os": "string",
      "releaseTimestamp": "2026-05-07T12:00:00.000Z",
      "sha1": "string",
      "url": "https://example.com",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `edition` | string | PrintNode client edition name. |
| `enabled` | boolean | Whether the download is enabled for the edition. |
| `filename` | string | Download filename. |
| `filesize` | number | Download file size in bytes. |
| `id` | number | Download identifier. |
| `os` | string | Supported operating system token. |
| `releaseTimestamp` | date | Release timestamp for the client build. |
| `sha1` | string | SHA1 digest of the client build. |
| `url` | string | Direct download URL for the client build. |
| `version` | string | Client version. |

## Native endpoint

Through the native PrintNode API, this operation is `PATCH /download/clients/:downloadSet` (base URL `https://api.printnode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-download-clients.md) for the provider-specific parameters and requirements.

