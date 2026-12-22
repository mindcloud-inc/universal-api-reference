# Weights & Biases: Read Object

Retrieves an object version from Weights & Biases.

```
POST https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/read-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weights & Biases `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/read-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "digest": "string",
    "object_id": "string",
    "project_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/read-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "digest": "string",
      "object_id": "string",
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
| `digest` | string | yes | The object version digest to read. |
| `object_id` | string | yes | The W&B Weave object ID to read. |
| `project_id` | string | yes | W&B project identifier in entity/project format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "obj": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `obj` | object | Object version metadata and value for the requested object digest. |

## Native endpoint

Through the native Weights & Biases API, this operation is `POST /obj/read` (base URL `https://trace.wandb.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-object.md) for the provider-specific parameters and requirements.

