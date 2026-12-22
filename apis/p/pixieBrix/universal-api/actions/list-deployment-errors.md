# PixieBrix: List Deployment Errors

Retrieves recent deployment errors from PixieBrix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/list-deployment-errors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixieBrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/list-deployment-errors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deploymentPk": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/list-deployment-errors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deploymentPk": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deploymentPk` | string | yes | PixieBrix deployment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "details": {},
      "id": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `details` | object |  |
| `id` | string |  |
| `message` | string |  |

## Native endpoint

Through the native PixieBrix API, this operation is `GET /api/deployments/:deployment_pk/errors/` (base URL `https://app.pixiebrix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deployment-errors.md) for the provider-specific parameters and requirements.

