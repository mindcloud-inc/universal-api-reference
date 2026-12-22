# Voiceflow: Delete Transcript Evaluation

Deletes an existing transcript evaluation from Voiceflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/delete-transcript-evaluation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voiceflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/delete-transcript-evaluation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "evaluationId": "69c580ec37fdbf37359057ee"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/delete-transcript-evaluation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "evaluationId": "69c580ec37fdbf37359057ee"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `evaluationId` | string | yes | ID of the transcript evaluation to target. Example: `69c580ec37fdbf37359057ee`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Voiceflow API returns.

## Native endpoint

Through the native Voiceflow API, this operation is `DELETE https://analytics-api.voiceflow.com/v1/transcript-evaluation/:evaluationId` (base URL `https://general-runtime.voiceflow.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-transcript-evaluation.md) for the provider-specific parameters and requirements.

