# Statsig: Get Layer Parameters

Retrieves layer parameters from Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/get-layer-parameters-post-v1-get-layer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/get-layer-parameters-post-v1-get-layer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "layerName": "Ava Chen",
    "user": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/get-layer-parameters-post-v1-get-layer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "layerName": "Ava Chen",
      "user": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `layerName` | string | yes | Name of the layer. |
| `user` | object | yes | Statsig user object containing at least one identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `statsigMetadata` | object | no | SDK metadata for diagnostics and exposure behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allocatedExperimentName": "Ava Chen",
      "name": "Ava Chen",
      "ruleID": "string",
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allocatedExperimentName` | string | Allocated experiment name, when present. |
| `name` | string | Layer name. |
| `ruleID` | string | Evaluated rule ID. |
| `value` | object | Layer parameter values. |

## Native endpoint

Through the native Statsig API, this operation is `POST /v1/get_layer` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-layer-parameters-post-v1-get-layer.md) for the provider-specific parameters and requirements.

