# Seam: Get Connect Webview

Retrieves a connect webview from Seam.

```
POST https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-connect-webview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-connect-webview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectWebviewId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-connect-webview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectWebviewId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connectWebviewId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptedCapabilities": [
        "string"
      ],
      "acceptedDevices": [
        "string"
      ],
      "acceptedProviders": [
        "string"
      ],
      "anyDeviceAllowed": true,
      "anyProviderAllowed": true,
      "authorizedAt": "2026-05-07T12:00:00.000Z",
      "automaticallyManageNewDevices": true,
      "connectedAccountId": "string",
      "connectWebviewId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customMetadata": {},
      "customRedirectFailureUrl": "https://example.com",
      "customRedirectUrl": "https://example.com",
      "deviceSelectionMode": "string",
      "loginSuccessful": true,
      "selectedProvider": "string",
      "status": "string",
      "url": "https://example.com",
      "waitForDeviceCreation": true,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptedCapabilities` | array<string> |  |
| `acceptedDevices` | array<string> |  |
| `acceptedProviders` | array<string> |  |
| `anyDeviceAllowed` | boolean |  |
| `anyProviderAllowed` | boolean |  |
| `authorizedAt` | date |  |
| `automaticallyManageNewDevices` | boolean |  |
| `connectedAccountId` | string |  |
| `connectWebviewId` | string |  |
| `createdAt` | date |  |
| `customMetadata` | object |  |
| `customRedirectFailureUrl` | string |  |
| `customRedirectUrl` | string |  |
| `deviceSelectionMode` | string |  |
| `loginSuccessful` | boolean |  |
| `selectedProvider` | string |  |
| `status` | string |  |
| `url` | string |  |
| `waitForDeviceCreation` | boolean |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Seam API, this operation is `POST /connect_webviews/get` (base URL `https://connect.getseam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connect-webview.md) for the provider-specific parameters and requirements.

