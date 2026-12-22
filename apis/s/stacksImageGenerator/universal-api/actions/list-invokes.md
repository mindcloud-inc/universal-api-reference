# 88stacks Image Generator: List Invokes

Retrieves image generation requests for a model in 88stacks Image Generator.

```
POST https://connect.mindcloud.co/v2/universal/apps/stacksImageGenerator/actions/list-invokes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 88stacks Image Generator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stacksImageGenerator/actions/list-invokes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stacksImageGenerator/actions/list-invokes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | Model ID whose invokes you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "prompt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `prompt` | string | Prompt text for an invoke item. Inferred conservatively from the official docs description that this endpoint returns a list of prompts for a model. |

## Native endpoint

Through the native 88stacks Image Generator API, this operation is `GET /api/v1/invokes` (base URL `https://api.88stacks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-invokes.md) for the provider-specific parameters and requirements.

