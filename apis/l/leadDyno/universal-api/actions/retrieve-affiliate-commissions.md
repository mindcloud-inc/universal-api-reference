# LeadDyno: Retrieve Affiliate Commissions

Retrieves commissions for a specific affiliate in LeadDyno.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-affiliate-commissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadDyno `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-affiliate-commissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-affiliate-commissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The affiliate ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliate": {},
      "amount": "string",
      "cancelled": true,
      "created_at": "string",
      "currency": "string",
      "date": "string",
      "due_at": "string",
      "id": 1,
      "note": "string",
      "paid": true,
      "purchase": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliate` | object |  |
| `amount` | string |  |
| `cancelled` | boolean |  |
| `created_at` | string |  |
| `currency` | string |  |
| `date` | string |  |
| `due_at` | string |  |
| `id` | number |  |
| `note` | string |  |
| `paid` | boolean |  |
| `purchase` | object |  |

## Native endpoint

Through the native LeadDyno API, this operation is `GET /affiliates/:id/commissions` (base URL `https://api.leaddyno.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-affiliate-commissions.md) for the provider-specific parameters and requirements.

