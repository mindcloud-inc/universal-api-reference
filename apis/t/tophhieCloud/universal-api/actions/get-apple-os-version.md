# Tophhie Cloud: Get Apple OS Version

Retrieves the latest Apple OS version for a device in Tophhie Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-apple-os-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-apple-os-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appleDeviceModel": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-apple-os-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appleDeviceModel": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appleDeviceModel` | string | yes | Apple hardware identifier, for example iPhone17,1. |
| `currentOSVersion` | string | no | Current Apple OS version to compare against. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appleDeviceModel": "string",
      "errorMessage": "string",
      "latestVersion": "string",
      "os": "string",
      "support": {},
      "updatePosted": "2026-05-07T12:00:00.000Z",
      "updateRequired": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appleDeviceModel` | string | Apple hardware identifier. |
| `errorMessage` | string | Error message when present. |
| `latestVersion` | string | Latest available OS version. |
| `os` | string | Apple operating system family. |
| `support` | object | Tophhie Cloud API support details. |
| `updatePosted` | date | Date the latest update was posted. |
| `updateRequired` | boolean | Whether the current version needs an update. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /appleosversion/{appleDeviceModel}` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-apple-os-version.md) for the provider-specific parameters and requirements.

