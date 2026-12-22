# CAMB.AI: Get Translated Text-to-Speech Status

Retrieves translated text-to-speech task status from CAMB.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/get-translated-text-to-speech-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CAMB.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/get-translated-text-to-speech-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/get-translated-text-to-speech-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `task_id` | string | yes | Task identifier returned by Create Translated Text-to-Speech. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "exception_reason": "string",
      "message": "string",
      "run_id": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exception_reason` | string | Provider-supplied failure reason when the task does not complete successfully. |
| `message` | string | Optional provider message returned alongside the task status. |
| `run_id` | number | Run identifier available once the task succeeds. |
| `status` | string | Current status of the translated text-to-speech task. |

## Native endpoint

Through the native CAMB.AI API, this operation is `GET /translated-tts/:task_id` (base URL `https://client.camb.ai/apis`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-translated-text-to-speech-status.md) for the provider-specific parameters and requirements.

