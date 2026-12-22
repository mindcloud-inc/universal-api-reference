# TimeRex: Get Team

Retrieves a team by ID from TimeRex.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeRex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-team/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-team/run', {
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
| `teamId` | string | yes | The TimeRex team identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "isPrimary": true,
      "name": "Ava Chen",
      "role": "string",
      "urlPath": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `isPrimary` | boolean |  |
| `name` | string |  |
| `role` | string |  |
| `urlPath` | string |  |

## Native endpoint

Through the native TimeRex API, this operation is `GET /teams/:teamId` (base URL `https://timerex.net/api/beta`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team.md) for the provider-specific parameters and requirements.

