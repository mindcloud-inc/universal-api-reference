# MoySklad: Get orders plot series report

Retrieves the orders plot series report from MoySklad.

```
POST https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-orders-plot-series-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoySklad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-orders-plot-series-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "interval": "day",
    "momentFrom": "2026-01-01 00:00:00",
    "momentTo": "2026-12-31 23:59:59"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-orders-plot-series-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "interval": "day",
      "momentFrom": "2026-01-01 00:00:00",
      "momentTo": "2026-12-31 23:59:59"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `interval` | string | yes | MoySklad interval argument. Default: `day`. |
| `momentFrom` | string | yes | MoySklad momentFrom argument. Default: `2026-01-01 00:00:00`. |
| `momentTo` | string | yes | MoySklad momentTo argument. Default: `2026-12-31 23:59:59`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "context": {},
      "meta": {},
      "series": [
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
| `series` | array<object> |  |

## Native endpoint

Through the native MoySklad API, this operation is `GET report/orders/plotseries` (base URL `https://api.moysklad.ru/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-orders-plot-series-report.md) for the provider-specific parameters and requirements.

