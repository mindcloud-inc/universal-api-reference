# Seam Universal API Examples

These examples use the MindCloud API key and Seam connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Workspace

Retrieves the current workspace from Seam.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-workspace/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "companyName": "Ava Chen",
      "connectPartnerName": "Ava Chen",
      "connectWebviewCustomization": {},
      "isPublishableKeyAuthEnabled": true,
      "isSandbox": true,
      "isSuspended": true,
      "name": "Ava Chen",
      "publishableKey": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Workspace action reference](actions/get-workspace.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/seam/latest/actions/get-workspace).

## Create Connect Webview

Creates a new connect webview in Seam.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/create-connect-webview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seam/actions/create-connect-webview/run', {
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

Example response:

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

See the full [Create Connect Webview action reference](actions/create-connect-webview.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/seam/latest/actions/create-connect-webview).
