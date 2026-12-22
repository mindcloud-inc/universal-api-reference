# Deskpro: Get Agent

Retrieves an agent record from Deskpro.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deskpro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | number | yes | The Deskpro agent id to retrieve. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentData": {
        "agentCallsEnabled": true,
        "agentCanUseForwarding": true,
        "agentChatEnabled": true,
        "agentType": "string",
        "availableStatus": "string",
        "forwardingLoggedOut": true,
        "forwardingNumber": "string",
        "forwardingNumberType": "string",
        "forwardingRingTimeout": 1,
        "lastOnline": "2026-05-07T12:00:00.000Z",
        "loginStatus": "string",
        "workStatusEnabled": true
      },
      "avatar": {
        "defaultUrlPattern": "https://example.com"
      },
      "displayName": "Ava Chen",
      "firstName": "Ava",
      "id": 1,
      "isAgent": true,
      "lastName": "Chen",
      "lastSeen": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "online": true,
      "onlineForChat": true,
      "primaryEmail": "ava@example.com",
      "titlePrefix": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentData.agentCallsEnabled` | boolean |  |
| `agentData.agentCanUseForwarding` | boolean |  |
| `agentData.agentChatEnabled` | boolean |  |
| `agentData.agentType` | string |  |
| `agentData.availableStatus` | string |  |
| `agentData.forwardingLoggedOut` | boolean |  |
| `agentData.forwardingNumber` | string |  |
| `agentData.forwardingNumberType` | string |  |
| `agentData.forwardingRingTimeout` | number |  |
| `agentData.lastOnline` | date |  |
| `agentData.loginStatus` | string |  |
| `agentData.workStatusEnabled` | boolean |  |
| `avatar.defaultUrlPattern` | string |  |
| `displayName` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `isAgent` | boolean |  |
| `lastName` | string |  |
| `lastSeen` | date |  |
| `name` | string |  |
| `online` | boolean |  |
| `onlineForChat` | boolean |  |
| `primaryEmail` | string |  |
| `titlePrefix` | string |  |

## Native endpoint

Through the native Deskpro API, this operation is `GET /agents/:agentId` (base URL `{{credentials.helpdeskUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent.md) for the provider-specific parameters and requirements.

