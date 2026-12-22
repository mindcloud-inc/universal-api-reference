# Socket: Get Integration Events

Retrieves organization integration events from Socket.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-integration-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-integration-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "integrationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-integration-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "integrationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `integrationId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[]` | array<object> |  |
| `items[].createdAt` | string |  |
| `items[].error` | string |  |
| `items[].id` | string |  |
| `items[].integrationId` | string |  |
| `items[].payload` | object |  |
| `items[].retryInfo` | array<object> |  |
| `items[].retryInfo[]` | object |  |
| `items[].retryInfo[].error` | string |  |
| `items[].retryInfo[].sentAt` | string |  |
| `items[].retryInfo[].statusCode` | number |  |
| `items[].sentAt` | string |  |
| `items[].statusCode` | number |  |
| `items[].type` | string |  |
| `items[].updatedAt` | string |  |

## Native endpoint

Through the native Socket API, this operation is `GET /orgs/:org_slug/settings/integrations/:integration_id/events` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-integration-events.md) for the provider-specific parameters and requirements.

