# Google Dialogflow: Delete Entity Type

Deletes an existing entity type from Google Dialogflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/delete-entity-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Dialogflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/delete-entity-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "projects/my-project/locations/global/agents/agent-id/entityTypes/entity-type-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/delete-entity-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "projects/my-project/locations/global/agents/agent-id/entityTypes/entity-type-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Required Dialogflow entity type resource name. Example: `projects/my-project/locations/global/agents/agent-id/entityTypes/entity-type-id`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `force` | boolean | no | Optional flag to force deletion when the provider supports it. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Google Dialogflow API returns.

## Native endpoint

Through the native Google Dialogflow API, this operation is `DELETE v3/:name` (base URL `https://dialogflow.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-entity-type.md) for the provider-specific parameters and requirements.

