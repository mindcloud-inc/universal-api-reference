# Envoice: Get Order Details

Retrieves order details from Envoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/envoice/actions/get-order-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Envoice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/envoice/actions/get-order-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/envoice/actions/get-order-details/run', {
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
| `id` | number | yes | Order identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Currency": {},
      "ErrorMessages": [
        "string"
      ],
      "Id": 1,
      "IsFaulted": true,
      "Items": [
        {}
      ],
      "Name": "Ava Chen",
      "Status": "string",
      "TotalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Currency` | object | Currency details. |
| `ErrorMessages` | array<string> | Error messages returned by Envoice. |
| `Id` | number | Order identifier. |
| `IsFaulted` | boolean | Whether the request failed. |
| `Items` | array<object> | Order line items. |
| `Name` | string | Order name. |
| `Status` | string | Order status. |
| `TotalAmount` | number | Total order amount. |

## Native endpoint

Through the native Envoice API, this operation is `GET order/details` (base URL `https://www.envoice.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-details.md) for the provider-specific parameters and requirements.

