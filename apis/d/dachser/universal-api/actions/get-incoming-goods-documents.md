# Dachser: Get Incoming Goods Documents

Retrieves incoming goods documents from Dachser.

```
POST https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-incoming-goods-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dachser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-incoming-goods-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-incoming-goods-documents/run', {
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
| `incomingGoodsNumber` | string | no | Incoming goods number. |
| `orderNumber` | string | no | Order number. |
| `supplierNumber` | string | no | Supplier number. |
| `supplierReferenceNumber1` | string | no | First supplier reference number. |
| `supplierReferenceNumber2` | string | no | Second supplier reference number. |
| `date` | date | no | Incoming goods date. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branchNumber` | number | no | DACHSER branch number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documents": [
        {}
      ],
      "id": "string",
      "incomingGoods": [
        {}
      ],
      "references": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documents` | array<object> |  |
| `id` | string |  |
| `incomingGoods` | array<object> |  |
| `references` | array<object> |  |

## Native endpoint

Through the native Dachser API, this operation is `GET /rest/v2/incominggoodsdocuments` (base URL `https://api-gateway.dachser.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-incoming-goods-documents.md) for the provider-specific parameters and requirements.

