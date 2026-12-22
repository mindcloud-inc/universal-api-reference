# HelpDesk: Get Agent

Retrieves an agent from HelpDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/get-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelpDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/get-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/get-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentID` | string | yes | Unique HelpDesk agent ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountID": "string",
      "autoassignment": true,
      "autoassignmentTeamIDs": [
        "string"
      ],
      "avatar": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "emailVerified": true,
      "flags": {},
      "ID": "string",
      "jobTitle": "string",
      "licenseID": 1,
      "name": "Ava Chen",
      "organizationOwner": true,
      "roles": [
        "string"
      ],
      "settings": {
        "emailNotificationsActive": true,
        "theme": "string",
        "timeZone": "string"
      },
      "signature": {
        "text": "string"
      },
      "status": "string",
      "teamIDs": [
        "string"
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountID` | string |  |
| `autoassignment` | boolean |  |
| `autoassignmentTeamIDs` | array<string> |  |
| `avatar` | string |  |
| `createdAt` | date |  |
| `email` | string |  |
| `emailVerified` | boolean |  |
| `flags` | object |  |
| `ID` | string |  |
| `jobTitle` | string |  |
| `licenseID` | number |  |
| `name` | string |  |
| `organizationOwner` | boolean |  |
| `roles` | array<string> |  |
| `settings` | object |  |
| `settings.emailNotificationsActive` | boolean |  |
| `settings.theme` | string |  |
| `settings.timeZone` | string |  |
| `signature` | object |  |
| `signature.text` | string |  |
| `status` | string |  |
| `teamIDs` | array<string> |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native HelpDesk API, this operation is `GET /v1/agents/:agentID` (base URL `https://api.helpdesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent.md) for the provider-specific parameters and requirements.

