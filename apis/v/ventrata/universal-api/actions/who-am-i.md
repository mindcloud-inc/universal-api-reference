# Ventrata: Who Am I

Retrieves reseller connection details from Ventrata.

```
POST https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/who-am-i/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ventrata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/who-am-i/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/who-am-i/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "connection": {
        "id": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "reseller": {
        "id": "string",
        "name": "Ava Chen"
      },
      "supplier": {
        "contact": {
          "address": "string",
          "email": "ava@example.com"
        },
        "endpoint": "string",
        "id": "string",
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
| `connection.id` | string |  |
| `connection.name` | string |  |
| `connection.type` | string |  |
| `reseller.id` | string |  |
| `reseller.name` | string |  |
| `supplier.contact.address` | string |  |
| `supplier.contact.email` | string |  |
| `supplier.endpoint` | string |  |
| `supplier.id` | string |  |
| `supplier.name` | string |  |

## Native endpoint

Through the native Ventrata API, this operation is `GET octo/whoami` (base URL `https://api.ventrata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/who-am-i.md) for the provider-specific parameters and requirements.

