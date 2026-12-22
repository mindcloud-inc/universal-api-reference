# Virtually: List Automations

Retrieves automations from your Virtually workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/virtually/actions/list-automations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Virtually `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/virtually/actions/list-automations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/virtually/actions/list-automations/run', {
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
      "actions": [
        {}
      ],
      "automationId": "string",
      "createdAt": 1,
      "CreatedBy": {},
      "name": "Ava Chen",
      "orgId": "string",
      "Trigger": {},
      "triggerId": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array<object> |  |
| `automationId` | string |  |
| `createdAt` | number |  |
| `CreatedBy` | object |  |
| `name` | string |  |
| `orgId` | string |  |
| `Trigger` | object |  |
| `triggerId` | string |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native Virtually API, this operation is `GET /api/v2/orgs/:orgId/automations` (base URL `https://app.tryvirtually.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-automations.md) for the provider-specific parameters and requirements.

