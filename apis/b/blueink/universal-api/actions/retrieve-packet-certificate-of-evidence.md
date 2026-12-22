# Blueink: Retrieve Packet Certificate of Evidence

Retrieves a packet certificate of evidence from Blueink.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueink/actions/retrieve-packet-certificate-of-evidence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blueink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueink/actions/retrieve-packet-certificate-of-evidence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueink/actions/retrieve-packet-certificate-of-evidence/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packetId` | string | yes | Packet ID to retrieve the certificate of evidence for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expires": "2026-05-07T12:00:00.000Z",
      "fileUrl": "https://example.com",
      "sha256": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expires` | date |  |
| `fileUrl` | string |  |
| `sha256` | string |  |

## Native endpoint

Through the native Blueink API, this operation is `GET /packets/:packetId/coe/` (base URL `https://api.blueink.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-packet-certificate-of-evidence.md) for the provider-specific parameters and requirements.

