# SMSGlobal: Get Auto Top-up

Retrieves auto top-up settings for the SMSGlobal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-auto-top-up/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-auto-top-up/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-auto-top-up/run', {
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
      "balanceAmount": 1,
      "balanceThreshold": 1,
      "card": {
        "number": "string",
        "type": "string"
      },
      "disabled": true,
      "periodicAmount": 1,
      "periodicEndDate": "2026-05-07T12:00:00.000Z",
      "periodicFrequency": 1,
      "periodicStartDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balanceAmount` | number | The auto top-up amount. |
| `balanceThreshold` | number | The auto top-up low balance threshold. |
| `card.number` | string | Masked credit card number. |
| `card.type` | string | Credit card type. |
| `disabled` | boolean | Whether auto top-up is disabled for the authenticated account. |
| `periodicAmount` | number | The periodic top-up amount. |
| `periodicEndDate` | date | The auto top-up end date. |
| `periodicFrequency` | number | The auto top-up periodic frequency. |
| `periodicStartDate` | date | The auto top-up start date. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/auto-topup` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-auto-top-up.md) for the provider-specific parameters and requirements.

