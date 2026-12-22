# SIGNL4: List Subscriptions

Retrieves subscriptions from SIGNL4.

```
POST https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SIGNL4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-subscriptions/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "elmEnabled": true,
      "externalAccountId": "string",
      "id": "string",
      "isBetaMember": true,
      "name": "Ava Chen",
      "nextBilling": "2026-05-07T12:00:00.000Z",
      "ownerId": "string",
      "planCode": "string",
      "planState": 1,
      "referralEnabled": true,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `currency` | string |  |
| `elmEnabled` | boolean |  |
| `externalAccountId` | string |  |
| `id` | string |  |
| `isBetaMember` | boolean |  |
| `name` | string |  |
| `nextBilling` | date |  |
| `ownerId` | string |  |
| `planCode` | string |  |
| `planState` | number |  |
| `referralEnabled` | boolean |  |
| `status` | number |  |

## Native endpoint

Through the native SIGNL4 API, this operation is `GET /v2/subscriptions` (base URL `https://connect.signl4.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscriptions.md) for the provider-specific parameters and requirements.

