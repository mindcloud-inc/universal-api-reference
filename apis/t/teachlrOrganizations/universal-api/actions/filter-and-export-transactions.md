# Teachlr Organizations: Filter And Export Transactions



```
POST https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/filter-and-export-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teachlr Organizations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/filter-and-export-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/filter-and-export-transactions/run', {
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
| `currency` | string | no | Filter transactions by currency. |
| `dateFrom` | string | no | Filter transactions created on or after this date. |
| `dateTo` | string | no | Filter transactions created on or before this date. |
| `format` | string | no | Optional export format. |
| `itemType` | string | no | Filter transactions by item type. |
| `search` | string | no | Search text for transactions. |
| `sort` | string | no | Transaction field to sort by. Default: `created_at`. |
| `status` | string | no | Filter transactions by status. |
| `ord` | string | no | Sort direction. Default: `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "createdAt": "string",
      "currency": "string",
      "id": 1,
      "itemType": "string",
      "status": "string",
      "userEmail": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `id` | number |  |
| `itemType` | string |  |
| `status` | string |  |
| `userEmail` | string |  |

## Native endpoint

Through the native Teachlr Organizations API, this operation is `GET /transactions` (base URL `https://api.teachlr.com/mindcloudteachlr337933/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/filter-and-export-transactions.md) for the provider-specific parameters and requirements.

