# Zoho Assist: Create Session

Creates a remote support or screen sharing session in Zoho Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/create-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/create-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/create-session/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerEmail` | string | no | Customer email to receive the join invitation. |
| `type` | string | no | Session type: rs for remote support, dm for screen sharing, cb for cobrowse. Default: `rs`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authkey": "string",
      "authtype": "string",
      "customerUrl": "https://example.com",
      "sessionId": "string",
      "technicianUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authkey` | string |  |
| `authtype` | string |  |
| `customerUrl` | string |  |
| `sessionId` | string |  |
| `technicianUrl` | string |  |

## Native endpoint

Through the native Zoho Assist API, this operation is `POST /session` (base URL `https://assist.zoho.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-session.md) for the provider-specific parameters and requirements.

