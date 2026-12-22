# AI21 Labs: Create Maestro Run

Creates a generic Maestro run in AI21 Labs.

```
POST https://connect.mindcloud.co/v2/universal/apps/aI21Labs/actions/create-maestro-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AI21 Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aI21Labs/actions/create-maestro-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "Describe the task or paste the text you want Maestro to handle."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aI21Labs/actions/create-maestro-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "Describe the task or paste the text you want Maestro to handle."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | The task, question, or source text to send to AI21 Maestro. Example: `Describe the task or paste the text you want Maestro to handle.`. |
| `budget` | string | no | AI21 reasoning budget such as low, medium, or high. One of: `0`, `1`, `2`. Default: `low`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `system_prompt` | string | no | Optional system instructions that further guide the generic Maestro run. Example: `Optional system instructions to guide the overall run.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data_sources": [
        {}
      ],
      "error": {},
      "id": "string",
      "requirements_result": {},
      "result": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data_sources` | array<object> | Data sources used by the run when AI21 provides them. |
| `error` | object | Error details when the run fails. |
| `id` | string | The AI21 Maestro run id. |
| `requirements_result` | object | Structured requirement-evaluation output when the prompt asks for it. |
| `result` | string | The final generated output when the run completes. |
| `status` | string | The current lifecycle status of the run. |

## Native endpoint

Through the native AI21 Labs API, this operation is `POST /maestro/runs` (base URL `https://api.ai21.com/studio/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-maestro-run.md) for the provider-specific parameters and requirements.

