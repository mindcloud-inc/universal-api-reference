# Daytona: Get Sandbox Region Quota

Retrieves the sandbox region quota from Daytona.

```
POST https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-sandbox-region-quota/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Daytona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-sandbox-region-quota/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sandboxId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-sandbox-region-quota/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sandboxId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sandboxId` | string | yes | ID of the sandbox. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organizationId": "string",
      "regionId": "string",
      "totalCpuQuota": 1,
      "totalDiskQuota": 1,
      "totalMemoryQuota": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organizationId` | string | The organization ID. |
| `regionId` | string | The region ID. |
| `totalCpuQuota` | number | The total CPU quota. |
| `totalDiskQuota` | number | The total disk quota. |
| `totalMemoryQuota` | number | The total memory quota. |

## Native endpoint

Through the native Daytona API, this operation is `GET /sandbox/[:sandboxId]/region-quota` (base URL `https://app.daytona.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sandbox-region-quota.md) for the provider-specific parameters and requirements.

