# QuickBooks Online: Get Item



```
POST https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickBooks Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": "[ \"25\",\"121\",\"38\",\"114\",\"44\"]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": "[ \"25\",\"121\",\"38\",\"114\",\"44\"]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | string | yes | QuickBooks Item Id. Default: `[ \"25\",\"121\",\"38\",\"114\",\"44\"]`. |
| `query` | string | no | Default: `select * from Item where Id in (ItemId) order by Metadata.LastUpdatedTime DESC`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "expenseAccountRef": {},
      "fullyQualifiedName": "Ava Chen",
      "id": "string",
      "incomeAccountRef": {},
      "metaData": {},
      "name": "Ava Chen",
      "qtyOnHand": 1,
      "syncToken": "string",
      "type": "string",
      "unitPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `expenseAccountRef` | object |  |
| `fullyQualifiedName` | string |  |
| `id` | string |  |
| `incomeAccountRef` | object |  |
| `metaData` | object |  |
| `name` | string |  |
| `qtyOnHand` | number |  |
| `syncToken` | string |  |
| `type` | string |  |
| `unitPrice` | number |  |

## Native endpoint

Through the native QuickBooks Online API, this operation is `GET /item/:itemId` (base URL `https://:quickbooksEnvironment/v3/company/:realmId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item.md) for the provider-specific parameters and requirements.

