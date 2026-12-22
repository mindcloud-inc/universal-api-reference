# ClickHouse: Get Service



```
POST https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickHouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string",
    "serviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string",
      "serviceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the organization that owns the service. |
| `serviceId` | string | yes | ID of the requested service. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clickhouseVersion": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dataWarehouseId": "string",
      "endpoints": [
        {}
      ],
      "id": "string",
      "idleScaling": true,
      "idleTimeoutMinutes": 1,
      "ipAccessList": [
        {}
      ],
      "isPrimary": true,
      "isReadonly": true,
      "maxReplicaMemoryGb": 1,
      "mcpEnabled": true,
      "minReplicaMemoryGb": 1,
      "name": "Ava Chen",
      "numReplicas": 1,
      "provider": "string",
      "region": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clickhouseVersion` | string | ClickHouse version. |
| `createdAt` | date | Service creation timestamp. |
| `dataWarehouseId` | string | Data warehouse ID. |
| `endpoints` | array<object> | Connection endpoints for the service. |
| `id` | string | ClickHouse service ID. |
| `idleScaling` | boolean | Whether idle scaling is enabled. |
| `idleTimeoutMinutes` | number | Idle timeout in minutes. |
| `ipAccessList` | array<object> | IP access list entries. |
| `isPrimary` | boolean | Whether this is the primary service. |
| `isReadonly` | boolean | Whether the service is read-only. |
| `maxReplicaMemoryGb` | number | Maximum memory per replica in GiB. |
| `mcpEnabled` | boolean | Whether MCP is enabled for the service. |
| `minReplicaMemoryGb` | number | Minimum memory per replica in GiB. |
| `name` | string | Service name. |
| `numReplicas` | number | Replica count. |
| `provider` | string | Cloud provider. |
| `region` | string | Cloud region. |
| `state` | string | Current service state. |

## Native endpoint

Through the native ClickHouse API, this operation is `GET /v1/organizations/[:organizationId]/services/[:serviceId]` (base URL `https://api.clickhouse.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service.md) for the provider-specific parameters and requirements.

