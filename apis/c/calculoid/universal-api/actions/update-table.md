# Calculoid: Update Table



```
POST https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/update-table/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calculoid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/update-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calculatorId": "109359",
    "tableId": "42",
    "name": "Pricing Table",
    "data": "col_a,col_b\\n1,2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/update-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "calculatorId": "109359",
      "tableId": "42",
      "name": "Pricing Table",
      "data": "col_a,col_b\\n1,2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `calculatorId` | string | yes | Calculoid calculator ID. Default: `0`. Example: `109359`. |
| `tableId` | string | yes | Calculoid table ID. Default: `0`. Example: `42`. |
| `name` | string | yes | Updated table name. Default: `MindCloud safe test table`. Example: `Pricing Table`. |
| `data` | string | yes | Updated table CSV data or structured data payload. Default: `key,value\nsample,1`. Example: `col_a,col_b\n1,2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alerts": [
        {
          "msg": "string",
          "type": "string"
        }
      ],
      "table": {
        "data": "string",
        "id": 1,
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alerts[].msg` | string |  |
| `alerts[].type` | string |  |
| `table.data` | string |  |
| `table.id` | number |  |
| `table.name` | string |  |

## Native endpoint

Through the native Calculoid API, this operation is `POST /calculator/:calculatorId/tables/:tableId/edit` (base URL `https://api.calculoid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-table.md) for the provider-specific parameters and requirements.

