# Dachser: List Transport Orders By Basket

Retrieves transport orders from a specific Dachser basket.

```
POST https://connect.mindcloud.co/v2/universal/apps/dachser/actions/list-transport-orders-by-basket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dachser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/list-transport-orders-by-basket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "basket": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dachser/actions/list-transport-orders-by-basket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "basket": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `basket` | string | yes | Transport order basket. |
| `dateFrom` | date | no | Filter transport orders from this date. |
| `dateTo` | date | no | Filter transport orders through this date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "consignee": {},
      "consignor": {},
      "forwarder": {},
      "id": 1,
      "labelQuantity": 1,
      "links": [
        {}
      ],
      "references": [
        {}
      ],
      "state": "string",
      "transportDate": "2026-05-07T12:00:00.000Z",
      "weight": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `consignee` | object |  |
| `consignor` | object |  |
| `forwarder` | object |  |
| `id` | number |  |
| `labelQuantity` | number |  |
| `links` | array<object> |  |
| `references` | array<object> |  |
| `state` | string |  |
| `transportDate` | date |  |
| `weight` | object |  |

## Native endpoint

Through the native Dachser API, this operation is `GET /rest/v2/transportorders/{basket}` (base URL `https://api-gateway.dachser.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transport-orders-by-basket.md) for the provider-specific parameters and requirements.

