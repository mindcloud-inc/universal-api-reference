# Extensiv 3PL Warehouse: Get Receiver

Retrieves a receiver from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-receiver
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-receiver?connectionId=$CONNECTION_ID&receiverId=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "receiverId": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-receiver?${params}`, {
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
| `receiverId` | number | yes | Extensiv receiver transaction identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `detail` | string | no | Optional receiver detail level. |
| `itemDetail` | string | no | Optional receiver item detail level. |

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

Through the native Extensiv 3PL Warehouse API, this operation is `GET /inventory/receivers/{receiver_id}` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-receiver.md) for the provider-specific parameters and requirements.

