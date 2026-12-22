# Ghost: List Offers

Retrieves offers from Ghost.

```
POST https://connect.mindcloud.co/v2/universal/apps/ghost/actions/list-offers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ghost `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ghost/actions/list-offers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ghost/actions/list-offers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "amount": 1,
      "cadence": "string",
      "code": "string",
      "createdAt": "string",
      "currency": {},
      "currencyRestriction": true,
      "displayDescription": "string",
      "displayTitle": "string",
      "duration": "string",
      "durationInMonths": {},
      "id": "string",
      "lastRedeemed": {},
      "name": "Ava Chen",
      "redemptionCount": 1,
      "redemptionType": "string",
      "status": "string",
      "tier": {
        "id": "string",
        "name": "Ava Chen"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `cadence` | string |  |
| `code` | string |  |
| `createdAt` | string |  |
| `currency` | object |  |
| `currencyRestriction` | boolean |  |
| `displayDescription` | string |  |
| `displayTitle` | string |  |
| `duration` | string |  |
| `durationInMonths` | object |  |
| `id` | string |  |
| `lastRedeemed` | object |  |
| `name` | string |  |
| `redemptionCount` | number |  |
| `redemptionType` | string |  |
| `status` | string |  |
| `tier.id` | string |  |
| `tier.name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Ghost API, this operation is `GET /offers/` (base URL `{{credentials.adminDomain}}/ghost/api/admin`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-offers.md) for the provider-specific parameters and requirements.

