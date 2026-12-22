# CINCEL: Get Team



```
POST https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/get-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CINCEL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/get-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/get-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | UUID of the team to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "darkLogo": "string",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "emoji": "string",
      "lightLogo": "string",
      "logoUrl": "https://example.com",
      "name": "Ava Chen",
      "role": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string | Team avatar URL. |
| `createdAt` | date | Team creation timestamp. |
| `darkLogo` | string | Dark theme logo URL. |
| `deletedAt` | date | Deletion timestamp when the team has been deleted. |
| `emoji` | string | Team emoji, when configured. |
| `lightLogo` | string | Light theme logo URL. |
| `logoUrl` | string | Primary team logo URL. |
| `name` | string | Team name. |
| `role` | string | Role of the current user in the team. |
| `updatedAt` | date | Team last update timestamp. |
| `uuid` | string | Unique team UUID. |
| `workspace` | string | Workspace UUID when the team belongs to a workspace. |

## Native endpoint

Through the native CINCEL API, this operation is `GET /teams/:uuid` (base URL `https://api.cincel.digital/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team.md) for the provider-specific parameters and requirements.

