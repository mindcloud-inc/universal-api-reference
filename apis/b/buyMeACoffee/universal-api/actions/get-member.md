# Buy Me a Coffee: Get Member

Retrieves a member from Buy Me a Coffee by membership ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/buyMeACoffee/actions/get-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buy Me a Coffee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buyMeACoffee/actions/get-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "7979"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buyMeACoffee/actions/get-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "7979"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The unique ID of the membership returned by the list memberships action. Example: `7979`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "messageVisibility": 1,
      "payerEmail": "ava@example.com",
      "payerName": "Ava Chen",
      "referer": "string",
      "subscriptionCancelledOn": "2026-05-07T12:00:00.000Z",
      "subscriptionCoffeeNum": 1,
      "subscriptionCoffeePrice": "string",
      "subscriptionCreatedOn": "2026-05-07T12:00:00.000Z",
      "subscriptionCurrency": "string",
      "subscriptionCurrentPeriodEnd": "2026-05-07T12:00:00.000Z",
      "subscriptionCurrentPeriodStart": "2026-05-07T12:00:00.000Z",
      "subscriptionDurationType": "string",
      "subscriptionId": 1,
      "subscriptionIsCancelled": true,
      "subscriptionIsCancelledAtPeriodEnd": true,
      "subscriptionMessage": "string",
      "subscriptionUpdatedOn": "2026-05-07T12:00:00.000Z",
      "transactionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `messageVisibility` | number |  |
| `payerEmail` | string |  |
| `payerName` | string |  |
| `referer` | string |  |
| `subscriptionCancelledOn` | date |  |
| `subscriptionCoffeeNum` | number |  |
| `subscriptionCoffeePrice` | string |  |
| `subscriptionCreatedOn` | date |  |
| `subscriptionCurrency` | string |  |
| `subscriptionCurrentPeriodEnd` | date |  |
| `subscriptionCurrentPeriodStart` | date |  |
| `subscriptionDurationType` | string |  |
| `subscriptionId` | number |  |
| `subscriptionIsCancelled` | boolean |  |
| `subscriptionIsCancelledAtPeriodEnd` | boolean |  |
| `subscriptionMessage` | string |  |
| `subscriptionUpdatedOn` | date |  |
| `transactionId` | string |  |

## Native endpoint

Through the native Buy Me a Coffee API, this operation is `GET /subscriptions/:id` (base URL `https://developers.buymeacoffee.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member.md) for the provider-specific parameters and requirements.

