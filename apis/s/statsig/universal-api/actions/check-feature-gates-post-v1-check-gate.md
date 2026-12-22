# Statsig: Check Feature Gates

Checks feature gates in Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/check-feature-gates-post-v1-check-gate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/check-feature-gates-post-v1-check-gate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gateName": "Ava Chen",
    "user": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/check-feature-gates-post-v1-check-gate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gateName": "Ava Chen",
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
| `gateName` | string | yes | Single gate name to check. Use this or gateNames. |
| `user` | object | yes | Statsig user object containing at least one identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gateNames` | list<string> | no | Array of gate names to check. Use this or gateName. |
| `statsigMetadata` | object | no | SDK metadata for diagnostics and exposure behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "group_name": "Ava Chen",
      "name": "Ava Chen",
      "rule_id": "string",
      "value": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `group_name` | string | Matched group name. |
| `name` | string | Gate name. |
| `rule_id` | string | Matched rule ID. |
| `value` | boolean | Whether the gate passes. |

## Native endpoint

Through the native Statsig API, this operation is `POST /v1/check_gate` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-feature-gates-post-v1-check-gate.md) for the provider-specific parameters and requirements.

