# QuickFile: Search Purchases



```
POST https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/search-purchases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/search-purchases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/search-purchases/run', {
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
      "currency": "string",
      "invoiceDescription": "string",
      "purchaseId": 1,
      "receiptDate": "2026-05-07T12:00:00.000Z",
      "supplierId": 1,
      "totalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string | Purchase currency. |
| `invoiceDescription` | string | Purchase invoice description. |
| `purchaseId` | number | QuickFile purchase identifier. |
| `receiptDate` | date | Purchase receipt date. |
| `supplierId` | number | Supplier identifier linked to the purchase. |
| `totalAmount` | number | Purchase gross total. |

## Native endpoint

Through the native QuickFile API, this operation is `POST /purchase/search` (base URL `https://api.quickfile.co.uk/1_2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-purchases.md) for the provider-specific parameters and requirements.

