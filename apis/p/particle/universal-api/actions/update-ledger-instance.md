# Particle: Update Ledger Instance



```
POST https://connect.mindcloud.co/v2/universal/apps/particle/actions/update-ledger-instance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Particle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/particle/actions/update-ledger-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "instance": {},
    "ledgerName": "Ava Chen",
    "scopeValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/particle/actions/update-ledger-instance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "instance": {},
      "ledgerName": "Ava Chen",
      "scopeValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `instance` | object | yes |  |
| `ledgerName` | string | yes |  |
| `scopeValue` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "instance": {
        "data": {},
        "name": "Ava Chen",
        "scope": {
          "type": "string"
        },
        "size_bytes": 1,
        "version": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `instance.data` | object |  |
| `instance.name` | string |  |
| `instance.scope.type` | string |  |
| `instance.size_bytes` | number |  |
| `instance.version` | string |  |

## Native endpoint

Through the native Particle API, this operation is `PUT /v1/ledgers/:ledgerName/instances/:scopeValue` (base URL `https://api.particle.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-ledger-instance.md) for the provider-specific parameters and requirements.

