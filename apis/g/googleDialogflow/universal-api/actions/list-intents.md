# Google Dialogflow: List Intents

Retrieves intents from Google Dialogflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/list-intents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Dialogflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/list-intents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parent": "projects/my-project/locations/global/agents/agent-id"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/list-intents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parent": "projects/my-project/locations/global/agents/agent-id"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `intentView` | string | no | Optional intent view controlling how much intent data is returned. |
| `parent` | string | yes | Required parent agent resource name. Example: `projects/my-project/locations/global/agents/agent-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "intents": [
        {}
      ],
      "nextPageToken": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `intents` | array<object> |  |
| `nextPageToken` | string |  |

## Native endpoint

Through the native Google Dialogflow API, this operation is `GET v3/:parent/intents` (base URL `https://dialogflow.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-intents.md) for the provider-specific parameters and requirements.

