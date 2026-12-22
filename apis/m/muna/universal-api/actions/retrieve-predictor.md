# Muna: Retrieve Predictor

Retrieves a predictor from Muna by tag.

```
POST https://connect.mindcloud.co/v2/universal/apps/muna/actions/retrieve-predictor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Muna `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/muna/actions/retrieve-predictor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tag": "my-predictor"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/muna/actions/retrieve-predictor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tag": "my-predictor"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tag` | string | yes | Predictor tag. Example: `my-predictor`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access": "string",
      "card": "string",
      "description": "string",
      "name": "Ava Chen",
      "owner": {
        "created": "string",
        "username": "Ava Chen"
      },
      "signature": {
        "inputs": {
          "description": "string",
          "name": "Ava Chen",
          "optional": true,
          "type": "string"
        },
        "outputs": {
          "name": "Ava Chen",
          "type": "string"
        }
      },
      "status": "string",
      "tag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access` | string |  |
| `card` | string |  |
| `description` | string |  |
| `name` | string |  |
| `owner` | object |  |
| `owner.created` | string |  |
| `owner.username` | string |  |
| `signature` | object |  |
| `signature.inputs` | array<object> |  |
| `signature.inputs.description` | string |  |
| `signature.inputs.name` | string |  |
| `signature.inputs.optional` | boolean |  |
| `signature.inputs.type` | string |  |
| `signature.outputs` | array<object> |  |
| `signature.outputs.name` | string |  |
| `signature.outputs.type` | string |  |
| `status` | string |  |
| `tag` | string |  |

## Native endpoint

Through the native Muna API, this operation is `GET /v1/predictors/{tag}` (base URL `https://api.muna.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-predictor.md) for the provider-specific parameters and requirements.

