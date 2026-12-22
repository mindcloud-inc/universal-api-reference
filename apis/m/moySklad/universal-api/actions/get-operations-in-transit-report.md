# MoySklad: Get operations in transit report

Retrieves the operations in transit report from MoySklad.

```
POST https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-operations-in-transit-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoySklad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-operations-in-transit-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filter": "assortment=https://api.moysklad.ru/api/remap/1.2/entity/product/89e05606-3ce8-11f1-0a80-161100021282"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-operations-in-transit-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filter": "assortment=https://api.moysklad.ru/api/remap/1.2/entity/product/89e05606-3ce8-11f1-0a80-161100021282"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | yes | MoySklad filter argument. Default: `assortment=https://api.moysklad.ru/api/remap/1.2/entity/product/89e05606-3ce8-11f1-0a80-161100021282`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "context": {},
      "meta": {},
      "rows": [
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
| `context` | object |  |
| `meta` | object |  |
| `rows` | array<object> |  |

## Native endpoint

Through the native MoySklad API, this operation is `GET report/byoperations/intransit` (base URL `https://api.moysklad.ru/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-operations-in-transit-report.md) for the provider-specific parameters and requirements.

