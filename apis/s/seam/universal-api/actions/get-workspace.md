# Seam: Get Workspace

Retrieves the current workspace from Seam.

```
POST https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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



## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyName` | string | Company name associated with the workspace. |
| `connectPartnerName` | string | Deprecated connect partner name. |
| `connectWebviewCustomization` | object | Workspace-level Connect Webview customization settings. |
| `isPublishableKeyAuthEnabled` | boolean | Whether publishable key auth is enabled. |
| `isSandbox` | boolean | Whether the workspace is a sandbox workspace. |
| `isSuspended` | boolean | Whether the sandbox workspace is suspended. |
| `name` | string | Workspace name. |
| `publishableKey` | string | Workspace publishable key when available. |
| `workspaceId` | string | Unique Seam workspace ID. |

## Native endpoint

Through the native Seam API, this operation is `POST /workspaces/get` (base URL `https://connect.getseam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

