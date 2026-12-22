# Encodian - General: Subscription Flowr And Vertr Status

Retrieves Flowr and Vertr subscription status from Encodian.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodianGeneral/actions/subscription-flowr-and-vertr-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - General `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianGeneral/actions/subscription-flowr-and-vertr-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianGeneral/actions/subscription-flowr-and-vertr-status/run', {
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
      "availableActionsMonth": 1,
      "availableActionsMonthDec": 1,
      "billingInterval": "string",
      "Errors": [
        "string"
      ],
      "expiryDate": "2026-05-07T12:00:00.000Z",
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "monthlyActions": 1,
      "OperationId": "string",
      "OperationStatus": "string",
      "subscriptionEnabled": true,
      "subscriptionLevel": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableActionsMonth` | number |  |
| `availableActionsMonthDec` | number |  |
| `billingInterval` | string |  |
| `Errors` | array<string> |  |
| `expiryDate` | date |  |
| `HttpStatusCode` | number |  |
| `HttpStatusMessage` | string |  |
| `monthlyActions` | number |  |
| `OperationId` | string |  |
| `OperationStatus` | string |  |
| `subscriptionEnabled` | boolean |  |
| `subscriptionLevel` | string |  |

## Native endpoint

Through the native Encodian - General API, this operation is `GET /api/v1/General/GetSubscriptionStatus` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/subscription-flowr-and-vertr-status.md) for the provider-specific parameters and requirements.

