# Starburst Galaxy: Get cluster



```
POST https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-cluster/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starburst Galaxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-cluster/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clusterId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-cluster/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clusterId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clusterId` | string | yes | Starburst Galaxy cluster ID. Docs also support URL-encoded lookup expressions such as name=value. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extended` | boolean | no | Whether to include extended cluster details when supported by Starburst Galaxy. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cloudRegionId": "string",
      "clusterId": "string",
      "clusterState": "string",
      "name": "Ava Chen",
      "trinoUri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cloudRegionId` | string | Cloud region ID. |
| `clusterId` | string | Cluster ID. |
| `clusterState` | string | Cluster state. |
| `name` | string | Cluster name. |
| `trinoUri` | string | Trino connection URL. |

## Native endpoint

Through the native Starburst Galaxy API, this operation is `GET /public/api/v1/cluster/{clusterId}` (base URL `https://mindcloud.galaxy.starburst.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cluster.md) for the provider-specific parameters and requirements.

