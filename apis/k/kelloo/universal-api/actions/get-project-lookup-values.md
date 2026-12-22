# Kelloo: Get Project Lookup Values

Retrieves values for a Kelloo project lookup.

```
POST https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-project-lookup-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kelloo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-project-lookup-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "priority_id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-project-lookup-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "priority_id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The project lookup field identifier, such as `priority_id`. Example: `priority_id`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Kelloo API returns.

## Native endpoint

Through the native Kelloo API, this operation is `GET /ProjectLookup` (base URL `https://plan.kelloo.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-lookup-values.md) for the provider-specific parameters and requirements.

