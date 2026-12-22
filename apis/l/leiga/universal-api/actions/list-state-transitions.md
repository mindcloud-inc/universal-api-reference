# Leiga: List State Transitions

Retrieves available state transitions from Leiga.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-state-transitions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-state-transitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "defId": 1,
    "stateId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-state-transitions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "defId": 1,
      "stateId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `defId` | number | yes | Workflow ID |
| `stateId` | number | yes | State ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "stateCategory": 1,
      "stateId": 1,
      "stateName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `stateCategory` | number |  |
| `stateId` | number |  |
| `stateName` | string |  |

## Native endpoint

Through the native Leiga API, this operation is `POST /workflow/list/next-state` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-state-transitions.md) for the provider-specific parameters and requirements.

