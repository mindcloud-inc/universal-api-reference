# Kelloo: Get Scenario

Retrieves a scenario record from Kelloo.

```
POST https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-scenario/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kelloo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-scenario/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "280"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-scenario/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "280"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Kelloo scenario ID to retrieve. Example: `280`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Kelloo API returns.

## Native endpoint

Through the native Kelloo API, this operation is `GET /Scenario` (base URL `https://plan.kelloo.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scenario.md) for the provider-specific parameters and requirements.

