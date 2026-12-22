# Halo Service Solutions: List Actions

Retrieves actions from Halo Service Solutions.

```
POST https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/list-actions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Halo Service Solutions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/list-actions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/list-actions/run', {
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
| `ticket_id` | number | no | The ticket id to get actions for. |
| `count` | number | no | Number of actions to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": [
        {}
      ],
      "record_count": 1,
      "ticket_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array<object> |  |
| `record_count` | number |  |
| `ticket_id` | number |  |

## Native endpoint

Through the native Halo Service Solutions API, this operation is `GET /Actions` (base URL `https://mindcloud.halopsa.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-actions.md) for the provider-specific parameters and requirements.

