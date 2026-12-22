# xMatters: Get a signal

Retrieves a signal from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-signal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-signal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-signal/run', {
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
| `signalId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticatedUser": {
        "firstName": "Ava",
        "id": "string",
        "lastName": "Chen",
        "links": {
          "self": "https://example.com"
        },
        "recipientType": "string",
        "targetName": "Ava Chen"
      },
      "httpResponse": "string",
      "icon": "string",
      "id": "string",
      "payloadType": "string",
      "received": "2026-05-07T12:00:00.000Z",
      "suppressedCount": 1,
      "trigger": {
        "id": "string",
        "name": "Ava Chen",
        "plan": {
          "id": "string",
          "links": {
            "self": "https://example.com"
          },
          "name": "Ava Chen"
        }
      },
      "triggerLabel": "string",
      "triggerOperation": "string",
      "triggerOutputs": "string",
      "triggerType": "string",
      "workflow": {
        "id": "string",
        "links": {
          "self": "https://example.com"
        },
        "name": "Ava Chen"
      },
      "workflowType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticatedUser.firstName` | string |  |
| `authenticatedUser.id` | string |  |
| `authenticatedUser.lastName` | string |  |
| `authenticatedUser.links.self` | string |  |
| `authenticatedUser.recipientType` | string |  |
| `authenticatedUser.targetName` | string |  |
| `httpResponse` | string |  |
| `icon` | string |  |
| `id` | string |  |
| `payloadType` | string |  |
| `received` | date |  |
| `suppressedCount` | number |  |
| `trigger.id` | string |  |
| `trigger.name` | string |  |
| `trigger.plan.id` | string |  |
| `trigger.plan.links.self` | string |  |
| `trigger.plan.name` | string |  |
| `triggerLabel` | string |  |
| `triggerOperation` | string |  |
| `triggerOutputs` | string |  |
| `triggerType` | string |  |
| `workflow.id` | string |  |
| `workflow.links.self` | string |  |
| `workflow.name` | string |  |
| `workflowType` | string |  |

## Native endpoint

Through the native xMatters API, this operation is `GET signals/{signalId}` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-signal.md) for the provider-specific parameters and requirements.

