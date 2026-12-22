# Eventzilla: Prepare Checkout

Retrieves checkout details for an event date from Eventzilla.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/prepare-checkout/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventzilla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/prepare-checkout/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1,
    "dateId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/prepare-checkout/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": 1,
      "dateId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | number | yes |  |
| `dateId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "discountEnabled": true,
      "paymentOptions": [
        {}
      ],
      "tax": {},
      "taxEnabled": true,
      "tickettypes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `discountEnabled` | boolean |  |
| `paymentOptions` | array<object> |  |
| `tax` | object |  |
| `taxEnabled` | boolean |  |
| `tickettypes` | array<object> |  |

## Native endpoint

Through the native Eventzilla API, this operation is `GET /checkout/prepare/:eventid/:dateid` (base URL `https://www.eventzillaapi.net/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/prepare-checkout.md) for the provider-specific parameters and requirements.

