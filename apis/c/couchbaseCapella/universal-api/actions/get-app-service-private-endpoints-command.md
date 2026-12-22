# Couchbase Capella: Get App Service Private Endpoints Command

Retrieves an app service private endpoints command from Couchbase Capella.

```
POST https://connect.mindcloud.co/v2/universal/apps/couchbaseCapella/actions/get-app-service-private-endpoints-command/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Couchbase Capella `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/couchbaseCapella/actions/get-app-service-private-endpoints-command/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/couchbaseCapella/actions/get-app-service-private-endpoints-command/run', {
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
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Operation result. |

## Native endpoint

Through the native Couchbase Capella API, this operation is `POST /v4/organizations/:organizationId/projects/:projectId/clusters/:clusterId/appservices/:appServiceId/privateEndpointService/privateEndpointCommand` (base URL `https://cloudapi.cloud.couchbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-service-private-endpoints-command.md) for the provider-specific parameters and requirements.

