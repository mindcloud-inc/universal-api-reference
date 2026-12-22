# Arize AX: Create Evaluator Version

Creates a new evaluator version in Arize AX.

```
POST https://connect.mindcloud.co/v2/universal/apps/arizeAX/actions/create-evaluator-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Arize AX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arizeAX/actions/create-evaluator-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "commitMessage": "string",
    "evaluatorId": "string",
    "templateConfig": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arizeAX/actions/create-evaluator-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "commitMessage": "string",
      "evaluatorId": "string",
      "templateConfig": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `commitMessage` | string | yes |  |
| `evaluatorId` | string | yes |  |
| `templateConfig` | object | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Arize AX API returns.

## Native endpoint

Through the native Arize AX API, this operation is `POST /v2/evaluators/{evaluator_id}/versions` (base URL `https://api.arize.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-evaluator-version.md) for the provider-specific parameters and requirements.

