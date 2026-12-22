# Weights & Biases: Get Feedback Payload Schema

Retrieves feedback payload schema from Weights & Biases.

```
POST https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-feedback-payload-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weights & Biases `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-feedback-payload-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-feedback-payload-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes | W&B project identifier in entity/project format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paths": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paths` | array<object> | Discovered feedback payload leaf paths and inferred value types. |

## Native endpoint

Through the native Weights & Biases API, this operation is `POST /feedback/payload_schema` (base URL `https://trace.wandb.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-feedback-payload-schema.md) for the provider-specific parameters and requirements.

