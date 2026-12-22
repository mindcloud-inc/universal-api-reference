# KEYZY: Get Encrypted License File

Validates a KEYZY license and retrieves an encrypted license file.

```
POST https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/get-encrypted-license-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KEYZY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/get-encrypted-license-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "string",
    "serial": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/get-encrypted-license-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "string",
      "serial": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes | A product code. |
| `deviceTag` | string | no | An operating system and bits information string. |
| `hostId` | string | no | An id to recognize the device. |
| `serial` | string | yes | A license serial number to validate. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native KEYZY API returns.

## Native endpoint

Through the native KEYZY API, this operation is `POST /licenses/encrypted-file` (base URL `https://api.keyzy.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-encrypted-license-file.md) for the provider-specific parameters and requirements.

