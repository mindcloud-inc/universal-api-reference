# Elastic Cloud: Get Deployment Upgrade Assistant Status

Retrieves deployment upgrade assistant status from Elastic Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-deployment-upgrade-assistant-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Elastic Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-deployment-upgrade-assistant-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deploymentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-deployment-upgrade-assistant-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deploymentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deploymentId` | string | yes | Identifier for the deployment. |
| `targetVersion` | string | no | Optional target version to include in the upgrade assistant request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": "string",
      "readyForUpgrade": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | string |  |
| `readyForUpgrade` | boolean |  |

## Native endpoint

Through the native Elastic Cloud API, this operation is `GET /deployments/:deployment_id/upgrade_assistant/status` (base URL `https://api.elastic-cloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deployment-upgrade-assistant-status.md) for the provider-specific parameters and requirements.

