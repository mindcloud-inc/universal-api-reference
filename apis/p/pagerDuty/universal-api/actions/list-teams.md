# PagerDuty: List Teams



```
POST https://connect.mindcloud.co/v2/universal/apps/pagerDuty/actions/list-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PagerDuty `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagerDuty/actions/list-teams/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagerDuty/actions/list-teams/run', {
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
| `query` | string | no | Filter teams by a free-text search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultRole": "string",
      "description": "string",
      "htmlUrl": "https://example.com",
      "id": "string",
      "name": "Ava Chen",
      "self": "string",
      "summary": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultRole` | string | The default non-member role for the team. |
| `description` | string | The description of the team. |
| `htmlUrl` | string | The PagerDuty web URL for the team. |
| `id` | string | The PagerDuty team ID. |
| `name` | string | The name of the team. |
| `self` | string | The API URL for the team. |
| `summary` | string | PagerDuty's short summary for the team. |
| `type` | string | The PagerDuty object type for the team. |

## Native endpoint

Through the native PagerDuty API, this operation is `GET /teams` (base URL `https://api.pagerduty.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-teams.md) for the provider-specific parameters and requirements.

