# Apideck: Get all consumer request logs

Retrieves consumer request logs from Apideck Vault.

```
POST https://connect.mindcloud.co/v2/universal/apps/apideck/actions/logsall/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apideck `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apideck/actions/logsall/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apideck/actions/logsall/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | object | no |  |
| `cursor` | string | no |  |
| `limit` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_style": "string",
      "base_url": "https://example.com",
      "child_request": true,
      "consumer_id": "string",
      "duration": 1,
      "error_message": "string",
      "execution": 1,
      "has_children": true,
      "http_method": "string",
      "id": "string",
      "latency": 1,
      "operation": {},
      "parent_id": "string",
      "path": "string",
      "sandbox": true,
      "service": {},
      "source_ip": "string",
      "status_code": 1,
      "success": true,
      "timestamp": "string",
      "unified_api": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_style` | string |  |
| `base_url` | string |  |
| `child_request` | boolean |  |
| `consumer_id` | string |  |
| `duration` | number |  |
| `error_message` | string |  |
| `execution` | number |  |
| `has_children` | boolean |  |
| `http_method` | string |  |
| `id` | string |  |
| `latency` | number |  |
| `operation` | object |  |
| `parent_id` | string |  |
| `path` | string |  |
| `sandbox` | boolean |  |
| `service` | object |  |
| `source_ip` | string |  |
| `status_code` | number |  |
| `success` | boolean |  |
| `timestamp` | string |  |
| `unified_api` | string |  |

## Native endpoint

Through the native Apideck API, this operation is `GET /vault/logs` (base URL `https://unify.apideck.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/logsall.md) for the provider-specific parameters and requirements.

