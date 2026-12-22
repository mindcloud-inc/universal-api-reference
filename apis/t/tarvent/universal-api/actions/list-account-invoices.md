# Tarvent: List Account Invoices

Retrieves account invoices from Tarvent.

```
POST https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-account-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tarvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-account-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-account-invoices/run', {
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
      "billPeriodEndUtc": "2026-05-07T12:00:00.000Z",
      "billPeriodStartUtc": "2026-05-07T12:00:00.000Z",
      "dueUtc": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "status": "string",
      "totalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billPeriodEndUtc` | date |  |
| `billPeriodStartUtc` | date |  |
| `dueUtc` | date |  |
| `id` | string |  |
| `status` | string |  |
| `totalAmount` | number |  |

## Native endpoint

Through the native Tarvent API, this operation is `POST /graphql` (base URL `https://api.tarvent.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-invoices.md) for the provider-specific parameters and requirements.

