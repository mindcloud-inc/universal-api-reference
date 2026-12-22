# BigML: Get Batch Prediction

Retrieves a batch prediction from BigML.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigML/actions/get-batch-prediction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigML `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigML/actions/get-batch-prediction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchPredictionId": "69cd1234abcd1234abcd1234"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigML/actions/get-batch-prediction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchPredictionId": "69cd1234abcd1234abcd1234"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchPredictionId` | string | yes | BigML batch prediction identifier suffix only (for example, 69cd1234abcd1234abcd1234). Do not include batchprediction/. Example: `69cd1234abcd1234abcd1234`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "created": "string",
      "name": "Ava Chen",
      "resource": "string",
      "status": {},
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | HTTP-like response code from BigML. |
| `created` | string | Creation timestamp. |
| `name` | string | Resource display name. |
| `resource` | string | BigML resource identifier. |
| `status` | object | BigML processing status object. |
| `updated` | string | Last update timestamp. |

## Native endpoint

Through the native BigML API, this operation is `GET /batchprediction/:batchPredictionId` (base URL `https://bigml.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-prediction.md) for the provider-specific parameters and requirements.

