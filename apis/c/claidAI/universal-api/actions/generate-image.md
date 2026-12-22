# Claid AI: Generate Image

Creates a generated image in Claid AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/generate-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Claid AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/generate-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "A delicious ceviche cheesecake slice"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/generate-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "A delicious ceviche cheesecake slice"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | Example: `A delicious ceviche cheesecake slice`. |
| `options` | object | no |  |
| `output` | string | no | Example: `storage://storage_1/output/`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "input": {},
      "output": [
        {}
      ],
      "profiling": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `input` | object | Input prompt metadata. |
| `output` | array<object> | Generated image outputs. |
| `profiling` | object | Execution profiling details. |

## Native endpoint

Through the native Claid AI API, this operation is `POST image/generate` (base URL `https://api.claid.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-image.md) for the provider-specific parameters and requirements.

