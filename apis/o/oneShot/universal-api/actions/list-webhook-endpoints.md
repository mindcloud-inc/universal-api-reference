# 1Shot: List Webhook Endpoints

Retrieves webhook endpoint configurations from 1Shot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-webhook-endpoints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1Shot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-webhook-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-webhook-endpoints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessId": "string",
      "created": 1,
      "deleted": true,
      "description": "string",
      "destinationUrl": "https://example.com",
      "id": "string",
      "lastPing": 1,
      "lastPingStatus": true,
      "name": "Ava Chen",
      "publicKey": "string",
      "updated": 1,
      "userId": "string",
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessId` | string |  |
| `created` | number |  |
| `deleted` | boolean |  |
| `description` | string |  |
| `destinationUrl` | string |  |
| `id` | string |  |
| `lastPing` | number |  |
| `lastPingStatus` | boolean |  |
| `name` | string |  |
| `publicKey` | string |  |
| `updated` | number |  |
| `userId` | string |  |
| `verified` | boolean |  |

## Native endpoint

Through the native 1Shot API, this operation is `GET /business/:businessId/webhooks/endpoints` (base URL `https://api.1shotapi.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhook-endpoints.md) for the provider-specific parameters and requirements.

