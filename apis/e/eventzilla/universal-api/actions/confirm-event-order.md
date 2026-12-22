# Eventzilla: Confirm Event Order

Confirms an event order in Eventzilla.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/confirm-event-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventzilla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/confirm-event-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "checkoutId": 1,
    "eventId": 1,
    "comments": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/confirm-event-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "checkoutId": 1,
      "eventId": 1,
      "comments": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `checkoutId` | number | yes | The checkout identifier to confirm. |
| `eventId` | number | yes | The Eventzilla event identifier. |
| `comments` | string | yes | Organizer comment to store with the confirmation. |
| `sendEmail` | boolean | no | Set false to avoid sending the confirmation email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "orderconfirm": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `orderconfirm` | string |  |

## Native endpoint

Through the native Eventzilla API, this operation is `POST /events/order/confirm` (base URL `https://www.eventzillaapi.net/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/confirm-event-order.md) for the provider-specific parameters and requirements.

