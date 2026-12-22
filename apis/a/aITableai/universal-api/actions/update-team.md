# AITable.ai: Update Team

Updates an existing team in AITable.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/update-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AITable.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/update-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string",
    "unitId": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/update-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "string",
      "unitId": "string",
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
| `spaceId` | string | yes | AITable space ID containing the team. |
| `unitId` | string | yes | AITable team unit ID to update. |
| `name` | string | yes | Updated team name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sequence` | number | no | Optional team ordering sequence. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "unitId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Updated team name. |
| `unitId` | string | Updated team unit ID. |

## Native endpoint

Through the native AITable.ai API, this operation is `PUT /fusion/v1/spaces/:spaceId/teams/:unitId` (base URL `https://aitable.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-team.md) for the provider-specific parameters and requirements.

