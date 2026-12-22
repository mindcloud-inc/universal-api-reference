# Basecamp: List Todolists

Retrieves to-do lists from a Basecamp to-do set.

```
POST https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-todolists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Basecamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-todolists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "6172410",
    "todosetId": "9660796929"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-todolists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "6172410",
      "todosetId": "9660796929"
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
| `todosetId` | number | yes | To-do set ID from the project's dock.todoset entry. Example: `9660796929`. |
| `status` | list<string> | no | Optional todolist status selector. One of: `active`, `archived`, `trashed`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Basecamp API returns.

## Native endpoint

Through the native Basecamp API, this operation is `GET /:accountId/todosets/:todosetId/todolists.json` (base URL `https://3.basecampapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-todolists.md) for the provider-specific parameters and requirements.

