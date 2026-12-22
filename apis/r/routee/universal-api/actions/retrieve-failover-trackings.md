# Routee: Retrieve Failover trackings

Retrieves failover tracking records from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-failover-trackings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-failover-trackings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-failover-trackings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingId` | string | yes | The tracking Id of a failover message |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationId": "string",
      "createdAt": "string",
      "messages": [
        [
          {}
        ]
      ],
      "originatingService": "string",
      "status": "string",
      "terminationChannel": "string",
      "totalPrice": 1,
      "trackingId": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationId` | string |  |
| `createdAt` | string |  |
| `messages[]` | array<object> |  |
| `messages[].body` | object |  |
| `messages[].body.action` | object |  |
| `messages[].body.action.caption` | string |  |
| `messages[].body.action.targetUrl` | string |  |
| `messages[].body.text` | string |  |
| `messages[].country` | string |  |
| `messages[].createdAt` | string |  |
| `messages[].expiredOnDeliveryAt` | string |  |
| `messages[].expireOnDelivery` | boolean |  |
| `messages[].failoverOnStatuses[]` | array<string> |  |
| `messages[].from` | string |  |
| `messages[].inboundUrl` | string |  |
| `messages[].order` | number |  |
| `messages[].price` | number |  |
| `messages[].status` | object |  |
| `messages[].status.name` | string |  |
| `messages[].status.reason` | object |  |
| `messages[].status.reason.description` | string |  |
| `messages[].status.reason.detailedStatus` | string |  |
| `messages[].status.updatedDate` | string |  |
| `messages[].to` | string |  |
| `messages[].trackingId` | string |  |
| `messages[].ttl` | number |  |
| `messages[].type` | string |  |
| `originatingService` | string |  |
| `status` | string |  |
| `terminationChannel` | string |  |
| `totalPrice` | number |  |
| `trackingId` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /failover/tracking/:trackingId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-failover-trackings.md) for the provider-specific parameters and requirements.

