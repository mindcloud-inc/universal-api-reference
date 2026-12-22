# Priority: Get Sales Order

Retrieves a sales order from Priority.

```
POST https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-sales-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-sales-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ordName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-sales-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ordName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ordName` | string | yes | Priority sales order key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CDES": "string",
      "CURDATE": "2026-05-07T12:00:00.000Z",
      "CUSTNAME": "Ava Chen",
      "ORDNAME": "Ava Chen",
      "ORDSTATUSDES": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CDES` | string |  |
| `CURDATE` | date |  |
| `CUSTNAME` | string |  |
| `ORDNAME` | string |  |
| `ORDSTATUSDES` | string |  |

## Native endpoint

Through the native Priority API, this operation is `GET /ORDERS(ORDNAME=':ordName')` (base URL `https://t.eu.priority-connect.online/odata/Priority/tabbtd38.ini/usdemo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sales-order.md) for the provider-specific parameters and requirements.

