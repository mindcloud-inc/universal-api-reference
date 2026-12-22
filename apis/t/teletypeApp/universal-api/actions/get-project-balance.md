# Teletype App: Get Project Balance

Retrieves project balance from Teletype App.

```
POST https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teletype App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-balance/run', {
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
      "balance": 1,
      "paidUntilDate": "2026-05-07T12:00:00.000Z",
      "promisedPayment": 1,
      "promoDaysRemain": 1,
      "promoEndDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `paidUntilDate` | date |  |
| `promisedPayment` | number |  |
| `promoDaysRemain` | number |  |
| `promoEndDate` | date |  |

## Native endpoint

Through the native Teletype App API, this operation is `GET /project/balance` (base URL `https://api.teletype.app/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-balance.md) for the provider-specific parameters and requirements.

