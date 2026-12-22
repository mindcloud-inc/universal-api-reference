# LeadDyno: Retrieve Commission Totals

Retrieves commission totals from your LeadDyno account.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-commission-totals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadDyno `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-commission-totals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-commission-totals/run', {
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
| `currency` | string | no | The commission currency code. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `affiliate_id` | number | no | The affiliate ID whose commissions are to be retrieved. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "total_cancelled_count": 1,
      "total_cost": "string",
      "total_count": 1,
      "total_due_cost": "string",
      "total_due_count": 1,
      "total_paid_cost": "string",
      "total_paid_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `total_cancelled_count` | number |  |
| `total_cost` | string |  |
| `total_count` | number |  |
| `total_due_cost` | string |  |
| `total_due_count` | number |  |
| `total_paid_cost` | string |  |
| `total_paid_count` | number |  |

## Native endpoint

Through the native LeadDyno API, this operation is `GET /commissions/totals` (base URL `https://api.leaddyno.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-commission-totals.md) for the provider-specific parameters and requirements.

