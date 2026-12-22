# Vercel: Get Deployment Events

Retrieves deployment events for a Vercel deployment.

```
POST https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-deployment-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vercel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-deployment-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idOrUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-deployment-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idOrUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idOrUrl` | string | yes | The unique identifier or hostname of the deployment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "deploymentId": "string",
      "id": "string",
      "serial": "string",
      "text": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | number |  |
| `deploymentId` | string |  |
| `id` | string |  |
| `serial` | string |  |
| `text` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Vercel API, this operation is `GET /v3/deployments/:idOrUrl/events` (base URL `https://api.vercel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deployment-events.md) for the provider-specific parameters and requirements.

