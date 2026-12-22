# Onfleet: Update Team

Updates an existing team in Onfleet.

```
POST https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/update-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Onfleet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/update-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/update-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | The Onfleet team ID. |
| `name` | string | no | A unique name for the team. |
| `workers[]` | array<string> | no | An array of worker IDs. |
| `managers[]` | array<string> | no | An array of managing administrator IDs. |
| `hub` | string | no | Optional. The ID of the team's hub. |
| `enableSelfAssignment` | boolean | no | Whether team self-assignment is enabled. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "enableSelfAssignment": true,
      "id": "string",
      "managers": [
        "string"
      ],
      "name": "Ava Chen",
      "tasks": [
        "string"
      ],
      "workers": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enableSelfAssignment` | boolean |  |
| `id` | string |  |
| `managers` | array<string> |  |
| `name` | string |  |
| `tasks` | array |  |
| `workers` | array<string> |  |

## Native endpoint

Through the native Onfleet API, this operation is `PUT /teams/:teamId` (base URL `https://onfleet.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-team.md) for the provider-specific parameters and requirements.

