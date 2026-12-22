# Kladana: Get Company Subscription

Retrieves company subscription details from Kladana.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-company-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-company-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-company-subscription/run', {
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
      "accountId": "string",
      "active": true,
      "expirationDate": "2026-05-07T12:00:00.000Z",
      "expires": "2026-05-07T12:00:00.000Z",
      "meta": {},
      "name": "Ava Chen",
      "plan": {},
      "trial": true,
      "userLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Kladana account identifier. |
| `active` | boolean | Whether the subscription is active. |
| `expirationDate` | date | Subscription expiration date. |
| `expires` | date | Subscription expiration timestamp. |
| `meta` | object | Kladana metadata reference. |
| `name` | string | Subscription or plan name. |
| `plan` | object | Subscription plan details. |
| `trial` | boolean | Whether the subscription is in trial mode. |
| `userLimit` | number | Allowed user count. |

## Native endpoint

Through the native Kladana API, this operation is `GET /accountSettings/subscription` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-subscription.md) for the provider-specific parameters and requirements.

