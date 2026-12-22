# FTrack: Search Entities

Searches entities in FTrack by terms and entity type.

```
POST https://connect.mindcloud.co/v2/universal/apps/fTrack/actions/search-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FTrack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fTrack/actions/search-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "expression": "project.name is \"Demo Project\"",
    "terms[]": [
      "string"
    ],
    "entityType": "Task"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fTrack/actions/search-entities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "expression": "project.name is \"Demo Project\"",
      "terms[]": ["string"],
      "entityType": "Task"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expression` | string | yes | Search expression to scope the results. Example: `project.name is "Demo Project"`. |
| `terms[]` | array<string> | yes | Search terms as a list of strings. |
| `entityType` | string | yes | Entity type to search, such as Task or AssetVersion. Example: `Task`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native FTrack API returns.

## Native endpoint

Through the native FTrack API, this operation is `POST /api` (base URL `{{credentials.serverUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-entities.md) for the provider-specific parameters and requirements.

