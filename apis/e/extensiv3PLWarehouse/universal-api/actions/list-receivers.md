# Extensiv 3PL Warehouse: List Receivers

Retrieves receivers from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-receivers
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-receivers?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-receivers?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `receiverID` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rql` | string | no | Optional Extensiv RQL expression for server-side filtering. |
| `detail` | string | no | Optional receiver detail level. |
| `itemDetail` | string | no | Optional receiver item detail level. |
| `purchaseOrderId` | number | no | Optional purchase order identifier. |
| `receiverType` | number | no | Optional receiver type selector. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externalId": "string",
      "poNum": "string",
      "receiverId": 1,
      "referenceNum": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalId` | string | External receiver identifier. |
| `poNum` | string | Related purchase order number. |
| `receiverId` | number | Receiver identifier. |
| `referenceNum` | string | Receiver reference number. |
| `status` | string | Receiver status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /inventory/receivers/:receiverID` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-receivers.md) for the provider-specific parameters and requirements.

