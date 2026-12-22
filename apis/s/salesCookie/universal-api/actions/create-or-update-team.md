# Sales Cookie: Create Or Update Team

Creates or updates a team in Sales Cookie by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesCookie/actions/create-or-update-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sales Cookie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesCookie/actions/create-or-update-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesCookie/actions/create-or-update-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Team name used to create or update the team. |
| `description` | string | no |  |
| `managerId` | string | no | Optional system user ID for the team manager. |
| `parentTeamId` | string | no | Optional parent team ID. |
| `managerCanViewResults` | boolean | no |  |
| `managerCanViewCredits` | boolean | no |  |
| `membersCanViewCredits` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "managerId": "string",
      "name": "Ava Chen",
      "parentTeamId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `managerId` | string |  |
| `name` | string |  |
| `parentTeamId` | string |  |

## Native endpoint

Through the native Sales Cookie API, this operation is `POST /Api/SetTeam` (base URL `https://salescookie.com/app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-team.md) for the provider-specific parameters and requirements.

