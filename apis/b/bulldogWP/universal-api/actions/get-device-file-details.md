# Bulldog-WP: Get inbound file details

Retrieves inbound file details from Bulldog-WP.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-file-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulldog-WP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-file-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "string",
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-file-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "string",
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | WhatsApp number device ID from Bulldog WP. |
| `fileId` | string | yes | Inbound file resource ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "caption": "string",
      "chat": "string",
      "error": "string",
      "errorCode": "string",
      "extension": "string",
      "filename": "Ava Chen",
      "format": "string",
      "kind": "string",
      "message": "string",
      "mime": "string",
      "size": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `caption` | string |  |
| `chat` | string |  |
| `error` | string |  |
| `errorCode` | string |  |
| `extension` | string |  |
| `filename` | string |  |
| `format` | string |  |
| `kind` | string |  |
| `message` | string |  |
| `mime` | string |  |
| `size` | number |  |
| `status` | number |  |

## Native endpoint

Through the native Bulldog-WP API, this operation is `GET /chat/{deviceId}/files/{fileId}` (base URL `https://api.bulldog-wp.co.il/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-device-file-details.md) for the provider-specific parameters and requirements.

