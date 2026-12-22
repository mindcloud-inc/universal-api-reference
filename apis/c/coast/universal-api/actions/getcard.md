# Coast: Get Card By ID



```
POST https://connect.mindcloud.co/v2/universal/apps/coast/actions/getcard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coast/actions/getcard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cardId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coast/actions/getcard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cardId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cardId` | string | yes | Coast card ID of the card to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "assignedPersonId": {},
      "fleetCardId": "string",
      "gasStationRestriction": "string",
      "id": "string",
      "last4": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `assignedPersonId` | object |  |
| `fleetCardId` | string |  |
| `gasStationRestriction` | string |  |
| `id` | string |  |
| `last4` | string |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Coast API, this operation is `GET /v2/cards/:cardId` (base URL `https://public.coastpay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/getcard.md) for the provider-specific parameters and requirements.

