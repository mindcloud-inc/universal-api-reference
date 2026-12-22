# xMatters: Get a communication plan

Retrieves a communication plan from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-communication-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-communication-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-communication-plan/run', {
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
| `embed` | string | no |  |
| `planId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessibleByAll": true,
      "created": "2026-05-07T12:00:00.000Z",
      "creator": {
        "externallyOwned": true,
        "firstName": "Ava",
        "id": "string",
        "language": "string",
        "lastName": "Chen",
        "links": {
          "self": "https://example.com"
        },
        "recipientType": "string",
        "site": {
          "id": "string",
          "links": {
            "self": "https://example.com"
          },
          "name": "Ava Chen"
        },
        "status": "string",
        "targetName": "Ava Chen",
        "timezone": "string",
        "webLogin": "string"
      },
      "editable": true,
      "enabled": true,
      "floodControl": true,
      "id": "string",
      "links": {
        "self": "https://example.com"
      },
      "loggingLevel": "string",
      "name": "Ava Chen",
      "planType": "string",
      "position": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessibleByAll` | boolean |  |
| `created` | date |  |
| `creator.externallyOwned` | boolean |  |
| `creator.firstName` | string |  |
| `creator.id` | string |  |
| `creator.language` | string |  |
| `creator.lastName` | string |  |
| `creator.links.self` | string |  |
| `creator.recipientType` | string |  |
| `creator.site.id` | string |  |
| `creator.site.links.self` | string |  |
| `creator.site.name` | string |  |
| `creator.status` | string |  |
| `creator.targetName` | string |  |
| `creator.timezone` | string |  |
| `creator.webLogin` | string |  |
| `editable` | boolean |  |
| `enabled` | boolean |  |
| `floodControl` | boolean |  |
| `id` | string |  |
| `links.self` | string |  |
| `loggingLevel` | string |  |
| `name` | string |  |
| `planType` | string |  |
| `position` | number |  |

## Native endpoint

Through the native xMatters API, this operation is `GET plans/{planId}` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-communication-plan.md) for the provider-specific parameters and requirements.

