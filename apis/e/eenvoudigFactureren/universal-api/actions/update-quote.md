# EenvoudigFactureren: Update Quote

Updates an existing quote in EenvoudigFactureren.

```
POST https://connect.mindcloud.co/v2/universal/apps/eenvoudigFactureren/actions/update-quote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EenvoudigFactureren `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eenvoudigFactureren/actions/update-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "quote_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eenvoudigFactureren/actions/update-quote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "quote_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `quote_id` | string | yes | EenvoudigFactureren quote ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "client_name": "Ava Chen",
      "date": "2026-05-07T12:00:00.000Z",
      "number": "string",
      "quote_id": 1,
      "status": "string",
      "total": 1,
      "uri": "string",
      "valid_until": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client_name` | string |  |
| `date` | date |  |
| `number` | string |  |
| `quote_id` | number |  |
| `status` | string |  |
| `total` | number |  |
| `uri` | string |  |
| `valid_until` | date |  |

## Native endpoint

Through the native EenvoudigFactureren API, this operation is `PUT /quotes/:quote_id` (base URL `https://eenvoudigfactureren.be/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-quote.md) for the provider-specific parameters and requirements.

