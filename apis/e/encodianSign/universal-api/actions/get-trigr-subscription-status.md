# Encodian - Sign: Get Trigr Subscription Status



```
POST https://connect.mindcloud.co/v2/universal/apps/encodianSign/actions/get-trigr-subscription-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianSign/actions/get-trigr-subscription-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianSign/actions/get-trigr-subscription-status/run', {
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
| `availableActionsMonth` | number | Number of triggers remaining for the current calendar month. |
| `availableActionsMonthDec` | number | Decimal trigger availability value. |
| `billingInterval` | string | Billing interval. |
| `Errors` | array<string> | Errors returned by Encodian. |
| `expiryDate` | date | Subscription expiry date and time. |
| `HttpStatusCode` | number | HTTP status code. |
| `HttpStatusMessage` | string | HTTP status message. |
| `monthlyActions` | number | Allowed triggers per month. |
| `OperationId` | string | Unique operation identifier. |
| `OperationStatus` | string | Operation status. |
| `subscriptionEnabled` | boolean | Whether the Encodian subscription is enabled. |
| `subscriptionLevel` | string | Current Encodian subscription level. |

## Native endpoint

Through the native Encodian - Sign API, this operation is `GET /api/v1/Trigr/GetTrigrSubscriptionStatus` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trigr-subscription-status.md) for the provider-specific parameters and requirements.

