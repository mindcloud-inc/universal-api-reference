# Basecamp: List Todos

Retrieves to-dos from a Basecamp to-do list.

```
POST https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-todos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Basecamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-todos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "6172410",
    "todolistId": "9660797199"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-todos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "6172410",
      "todolistId": "9660797199"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Basecamp account ID (numeric string). Example: `6172410`. |
| `todolistId` | number | yes | To-do list ID returned by List Todolists. Example: `9660797199`. |
| `status` | list<string> | no | Optional todo status selector. One of: `active`, `archived`, `trashed`. |
| `completed` | boolean | no | Optional completion-state selector. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Basecamp API returns.

## Native endpoint

Through the native Basecamp API, this operation is `GET /:accountId/todolists/:todolistId/todos.json` (base URL `https://3.basecampapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-todos.md) for the provider-specific parameters and requirements.

