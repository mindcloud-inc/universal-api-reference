# Seam: List Connect Webviews

Retrieves a list of connect webviews from Seam.

```
POST https://connect.mindcloud.co/v2/universal/apps/seam/actions/list-connect-webviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seam `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/list-connect-webviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seam/actions/list-connect-webviews/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerKey` | string | no | Customer key for which you want to list connect webviews. |
| `search` | string | no | Search string for connect webviews. |
| `userIdentifierKey` | string | no | Your user ID for the user by which you want to filter connect webviews. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptedProviders": [
        "string"
      ],
      "anyProviderAllowed": true,
      "authorizedAt": "2026-05-07T12:00:00.000Z",
      "automaticallyManageNewDevices": true,
      "connectedAccountId": "string",
      "connectWebviewId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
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
| `acceptedProviders` | array<string> |  |
| `anyProviderAllowed` | boolean |  |
| `authorizedAt` | date |  |
| `automaticallyManageNewDevices` | boolean |  |
| `connectedAccountId` | string |  |
| `connectWebviewId` | string |  |
| `createdAt` | date |  |
| `deviceSelectionMode` | string |  |
| `loginSuccessful` | boolean |  |
| `selectedProvider` | string |  |
| `status` | string |  |
| `url` | string |  |
| `waitForDeviceCreation` | boolean |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Seam API, this operation is `POST /connect_webviews/list` (base URL `https://connect.getseam.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-connect-webviews.md) for the provider-specific parameters and requirements.

