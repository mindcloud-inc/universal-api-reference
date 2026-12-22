# PayWhirl: List Subscribers

Retrieves subscribers from PayWhirl.

```
POST https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PayWhirl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/list-subscribers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | no | Optional keyword filter. |
| `limit` | number | no | Number of subscriber records to return. |
| `order` | string | no | Overall result order. Use asc, desc, or rand. |
| `orderDirection` | string | no | Sort direction. Use asc or desc. |
| `orderKey` | string | no | Subscriber field to sort by. |
| `startingAfter` | number | no | Return subscribers with subscription IDs greater than this value. |
| `startingBefore` | number | no | Return subscribers with subscription IDs lower than this value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "currentPeriodEnd": 1,
      "currentPeriodStart": 1,
      "customerId": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "installmentPlan": 1,
      "installmentsLeft": 1,
      "lastName": "Chen",
      "planId": 1,
      "profile": [
        {
          "answer": "string",
          "label": "string",
          "name": "Ava Chen"
        }
      ],
      "quantity": 1,
      "subscriptionId": 1,
      "updatedAt": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `currentPeriodEnd` | number |  |
| `currentPeriodStart` | number |  |
| `customerId` | number |  |
| `email` | string |  |
| `firstName` | string |  |
| `installmentPlan` | number |  |
| `installmentsLeft` | number |  |
| `lastName` | string |  |
| `planId` | number |  |
| `profile[].answer` | string |  |
| `profile[].label` | string |  |
| `profile[].name` | string |  |
| `quantity` | number |  |
| `subscriptionId` | number |  |
| `updatedAt` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native PayWhirl API, this operation is `GET /subscribers` (base URL `https://api.paywhirl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

