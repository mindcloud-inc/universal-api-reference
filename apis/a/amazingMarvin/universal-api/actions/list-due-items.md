# Amazing Marvin: List Due Items

Retrieves open due tasks and projects from Amazing Marvin.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/list-due-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazing Marvin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/list-due-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/list-due-items/run', {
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
| `by` | string | no | Date in YYYY-MM-DD format. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Amazing Marvin API returns.

## Native endpoint

Through the native Amazing Marvin API, this operation is `GET /dueItems` (base URL `https://serv.amazingmarvin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-due-items.md) for the provider-specific parameters and requirements.

