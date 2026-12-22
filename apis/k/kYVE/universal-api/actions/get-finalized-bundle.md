# KYVE: Get Finalized Bundle



```
POST https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-finalized-bundle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KYVE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-finalized-bundle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "poolId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-finalized-bundle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "poolId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `poolId` | string | yes | Pool ID for the finalized bundle. |
| `id` | string | yes | Finalized bundle ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bundle_summary": "string",
      "compression_id": "string",
      "data_hash": "string",
      "finalized_at": {},
      "from_index": "string",
      "from_key": "string",
      "id": "string",
      "pool_id": "string",
      "stake_security": {},
      "storage_id": "string",
      "storage_provider_id": "string",
      "to_index": "string",
      "to_key": "string",
      "uploader": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bundle_summary` | string |  |
| `compression_id` | string |  |
| `data_hash` | string |  |
| `finalized_at` | object |  |
| `from_index` | string |  |
| `from_key` | string |  |
| `id` | string |  |
| `pool_id` | string |  |
| `stake_security` | object |  |
| `storage_id` | string |  |
| `storage_provider_id` | string |  |
| `to_index` | string |  |
| `to_key` | string |  |
| `uploader` | string |  |

## Native endpoint

Through the native KYVE API, this operation is `GET /kyve/v1/bundles/{pool_id}/{id}` (base URL `https://api.kyve.network`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-finalized-bundle.md) for the provider-specific parameters and requirements.

