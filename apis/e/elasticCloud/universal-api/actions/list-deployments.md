# Elastic Cloud: List Deployments

Retrieves deployments from Elastic Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/list-deployments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Elastic Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/list-deployments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/list-deployments/run', {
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
      "deployments": [
        {
          "id": "string",
          "metadata": {
            "hidden": true,
            "organizationId": "string",
            "systemOwned": true
          },
          "name": "Ava Chen",
          "resources": [
            {
              "cloudId": "string",
              "elasticsearchClusterRefId": "string",
              "id": "string",
              "kind": "string",
              "refId": "string",
              "region": "string"
            }
          ]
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
| `deployments[].id` | string |  |
| `deployments[].metadata.hidden` | boolean |  |
| `deployments[].metadata.organizationId` | string |  |
| `deployments[].metadata.systemOwned` | boolean |  |
| `deployments[].name` | string |  |
| `deployments[].resources[].cloudId` | string |  |
| `deployments[].resources[].elasticsearchClusterRefId` | string |  |
| `deployments[].resources[].id` | string |  |
| `deployments[].resources[].kind` | string |  |
| `deployments[].resources[].refId` | string |  |
| `deployments[].resources[].region` | string |  |

## Native endpoint

Through the native Elastic Cloud API, this operation is `GET /deployments` (base URL `https://api.elastic-cloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deployments.md) for the provider-specific parameters and requirements.

