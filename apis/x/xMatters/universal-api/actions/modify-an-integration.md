# xMatters: Modify an Integration

Updates an Integration in your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/modify-an-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/modify-an-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/modify-an-integration/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deployed` | boolean | no |  |
| `id` | string | no |  |
| `planId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deployed": true,
      "endpoint": {
        "id": "string",
        "links": {
          "self": "https://example.com"
        },
        "plan": {
          "id": "string",
          "links": {
            "self": "https://example.com"
          }
        }
      },
      "environment": "string",
      "form": {
        "id": "string",
        "links": {
          "self": "https://example.com"
        }
      },
      "id": "string",
      "integrationType": "string",
      "name": "Ava Chen",
      "operation": "string",
      "plan": {
        "id": "string",
        "links": {
          "self": "https://example.com"
        }
      },
      "triggeredBy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deployed` | boolean |  |
| `endpoint.id` | string |  |
| `endpoint.links.self` | string |  |
| `endpoint.plan.id` | string |  |
| `endpoint.plan.links.self` | string |  |
| `environment` | string |  |
| `form.id` | string |  |
| `form.links.self` | string |  |
| `id` | string |  |
| `integrationType` | string |  |
| `name` | string |  |
| `operation` | string |  |
| `plan.id` | string |  |
| `plan.links.self` | string |  |
| `triggeredBy` | string |  |

## Native endpoint

Through the native xMatters API, this operation is `POST plans/{planId}/integrations` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/modify-an-integration.md) for the provider-specific parameters and requirements.

