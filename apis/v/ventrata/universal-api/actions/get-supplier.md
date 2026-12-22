# Ventrata: Get Supplier

Retrieves a supplier from Ventrata.

```
POST https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-supplier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ventrata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-supplier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "supplierId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-supplier/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "supplierId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `supplierId` | string | yes | Supplier identifier from Ventrata. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
        "address": "string",
        "email": "ava@example.com"
      },
      "endpoint": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact.address` | string |  |
| `contact.email` | string |  |
| `endpoint` | string |  |
| `id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Ventrata API, this operation is `GET octo/suppliers/:supplierId` (base URL `https://api.ventrata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supplier.md) for the provider-specific parameters and requirements.

