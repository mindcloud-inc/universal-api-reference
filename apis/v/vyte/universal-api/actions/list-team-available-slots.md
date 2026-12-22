# Vyte: List Team Available Slots

Retrieves available team slots from Vyte.

```
POST https://connect.mindcloud.co/v2/universal/apps/vyte/actions/list-team-available-slots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vyte `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vyte/actions/list-team-available-slots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vyte/actions/list-team-available-slots/run', {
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
| `duration` | string | no | Meeting duration in minutes. Default: `30`. |
| `from` | string | no | Start date or datetime for the search window. Default: `2026-04-01`. |
| `teamId` | string | no | Return slots for this team. Default: `69cabc5f0e9b6ada997863f2`. |
| `to` | string | no | End date or datetime for the search window. Default: `2026-04-02`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "from": "string",
      "slots": [
        {}
      ],
      "timezone": "string",
      "to": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `from` | string |  |
| `slots` | array<object> |  |
| `timezone` | string |  |
| `to` | string |  |

## Native endpoint

Through the native Vyte API, this operation is `GET v2/slots` (base URL `https://api.vyte.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-team-available-slots.md) for the provider-specific parameters and requirements.

