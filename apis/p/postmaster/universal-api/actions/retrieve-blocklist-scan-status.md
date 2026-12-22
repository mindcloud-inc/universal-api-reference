# Postmaster+: Retrieve Blocklist Scan Status

Retrieves blocklist scan status from Postmaster+.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-blocklist-scan-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmaster+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-blocklist-scan-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-blocklist-scan-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ULID of the blocklist check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blocklisted": true,
      "completedAt": "string",
      "creditsUsed": 1,
      "errorMessage": "string",
      "id": "string",
      "message": "string",
      "startedAt": "string",
      "status": "string",
      "totalHostsDetected": "string",
      "uniqueHostsChecked": 1,
      "urlsScanned": 1,
      "urlsSkipped": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blocklisted` | boolean | Whether any host is blocklisted. |
| `completedAt` | string | Completion timestamp. |
| `creditsUsed` | number | Credits consumed. |
| `errorMessage` | string | Provider error message. |
| `id` | string | Blocklist check ULID. |
| `message` | string | Provider message. |
| `startedAt` | string | Start timestamp. |
| `status` | string | Check status. |
| `totalHostsDetected` | string | Number of detected hosts when available. |
| `uniqueHostsChecked` | number | Number of unique hosts checked. |
| `urlsScanned` | number | Number of scanned URLs. |
| `urlsSkipped` | number | Number of skipped URLs. |

## Native endpoint

Through the native Postmaster+ API, this operation is `GET /api/v1/blocklist/scan/status/:id` (base URL `https://postmasterplus.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-blocklist-scan-status.md) for the provider-specific parameters and requirements.

