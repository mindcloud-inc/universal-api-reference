# Weaviate Vector Store: Get Cluster Nodes

Retrieves node status from Weaviate.

```
POST https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/get-cluster-nodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weaviate Vector Store `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/get-cluster-nodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/get-cluster-nodes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "nodes": [
        {
          "batchStats": {
            "ratePerSecond": 1
          },
          "gitHash": "string",
          "name": "Ava Chen",
          "operationalMode": "string",
          "status": "string",
          "version": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nodes[].batchStats.ratePerSecond` | number |  |
| `nodes[].gitHash` | string |  |
| `nodes[].name` | string |  |
| `nodes[].operationalMode` | string |  |
| `nodes[].status` | string |  |
| `nodes[].version` | string |  |

## Native endpoint

Through the native Weaviate Vector Store API, this operation is `GET /v1/nodes` (base URL `https://tl3apaxxsoiuwhpnsdv19a.c0.us-west3.gcp.weaviate.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cluster-nodes.md) for the provider-specific parameters and requirements.

