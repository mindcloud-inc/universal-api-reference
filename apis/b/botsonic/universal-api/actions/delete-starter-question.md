# Botsonic: Delete Starter Question

Deletes an existing starter question from Botsonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/delete-starter-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botsonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/delete-starter-question/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "starterQuestionId": "starter_question_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/delete-starter-question/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "starterQuestionId": "starter_question_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `starterQuestionId` | string | yes | starter_question_id of the starter question. Example: `starter_question_123`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Botsonic API returns.

## Native endpoint

Through the native Botsonic API, this operation is `DELETE /v1/business/bot-starter-questions/:starterQuestionId` (base URL `https://api.botsonic.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-starter-question.md) for the provider-specific parameters and requirements.

