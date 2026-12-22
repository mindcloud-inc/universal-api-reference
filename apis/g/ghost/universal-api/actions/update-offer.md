# Ghost: Update Offer

Updates an existing offer in Ghost.

```
POST https://connect.mindcloud.co/v2/universal/apps/ghost/actions/update-offer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ghost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ghost/actions/update-offer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ghost/actions/update-offer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `offers[0].name` | string | no |  |
| `offers[0].code` | string | no |  |
| `offers[0].displayTitle` | string | no |  |
| `offers[0].displayDescription` | string | no |  |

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

Through the native Ghost API, this operation is `PUT /offers/:id/` (base URL `{{credentials.adminDomain}}/ghost/api/admin`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-offer.md) for the provider-specific parameters and requirements.

