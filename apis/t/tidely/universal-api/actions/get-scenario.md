# Tidely: Get Scenario



```
POST https://connect.mindcloud.co/v2/universal/apps/tidely/actions/get-scenario/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tidely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tidely/actions/get-scenario/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tidely/actions/get-scenario/run', {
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
| `scenarioId` | string | no | Tidely scenario ID to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isBaseCase": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Tidely scenario ID. |
| `isBaseCase` | boolean | Whether the scenario is the base case. |
| `name` | string | Scenario name. |

## Native endpoint

Through the native Tidely API, this operation is `GET /api/v1/open-api/scenarios/:scenarioId` (base URL `https://api.tidely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scenario.md) for the provider-specific parameters and requirements.

