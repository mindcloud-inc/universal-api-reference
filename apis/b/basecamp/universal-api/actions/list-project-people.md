# Basecamp: List Project People

Retrieves people for a project in Basecamp.

```
POST https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-project-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Basecamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-project-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "6172410",
    "projectId": "46425319"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/list-project-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "6172410",
      "projectId": "46425319"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Basecamp account ID. Example: `6172410`. |
| `projectId` | number | yes | Basecamp project ID. Example: `46425319`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Basecamp API returns.

## Native endpoint

Through the native Basecamp API, this operation is `GET /:accountId/projects/:projectId/people.json` (base URL `https://3.basecampapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-people.md) for the provider-specific parameters and requirements.

