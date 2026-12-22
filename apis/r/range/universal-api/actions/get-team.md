# Range: Get Team

Retrieve a team by its Range team ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/range/actions/get-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Range `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/range/actions/get-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/range/actions/get-team/run', {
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
| `teamId` | string | no | The Range team ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "childTeams": [
        {}
      ],
      "parentTeams": [
        {}
      ],
      "team": {},
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `childTeams` | array<object> |  |
| `parentTeams` | array<object> |  |
| `team` | object |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Range API, this operation is `GET /v1/teams/:teamId` (base URL `https://api.range.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team.md) for the provider-specific parameters and requirements.

