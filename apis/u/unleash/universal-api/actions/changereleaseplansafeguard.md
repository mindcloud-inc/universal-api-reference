# Unleash: [Beta] Change A Release Plan Safeguard

Changes a release plan safeguard in Unleash.

```
POST https://connect.mindcloud.co/v2/universal/apps/unleash/actions/changereleaseplansafeguard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unleash `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unleash/actions/changereleaseplansafeguard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string",
    "featureName": "Ava Chen",
    "environment": "string",
    "body": {},
    "planId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unleash/actions/changereleaseplansafeguard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string",
      "featureName": "Ava Chen",
      "environment": "string",
      "body": {},
      "planId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Required path parameter. |
| `featureName` | string | yes | Required path parameter. |
| `environment` | string | yes | Required path parameter. |
| `body` | object | yes | Required JSON request body. |
| `planId` | string | yes | Required path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "message": "string",
      "name": "Ava Chen",
      "success": true,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp. |
| `description` | string | Resource description. |
| `id` | string | Resource identifier. |
| `message` | string | Response message. |
| `name` | string | Resource name. |
| `success` | boolean | Whether the operation succeeded. |
| `updatedAt` | date | Last update timestamp. |

## Native endpoint

Through the native Unleash API, this operation is `PUT /api/admin/projects/{project}/features/{featureName}/environments/{environment}/release-plans/{planId}/safeguards` (base URL `https://us.app.getunleash.io/uspp0456`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/changereleaseplansafeguard.md) for the provider-specific parameters and requirements.

