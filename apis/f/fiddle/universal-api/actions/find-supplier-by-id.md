# Fiddle: Find Supplier by ID

Finds a supplier in Fiddle by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/find-supplier-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiddle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/find-supplier-by-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/find-supplier-by-id/run', {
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
| `supplierId` | string | yes | Supplier ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "supplier": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "name": "Ava Chen",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `supplier` | object |  |
| `supplier.createdAt` | date |  |
| `supplier.id` | string |  |
| `supplier.name` | string |  |
| `supplier.updatedAt` | date |  |

## Native endpoint

Through the native Fiddle API, this operation is `GET /suppliers/:supplierId` (base URL `https://fiddle.io/rest/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-supplier-by-id.md) for the provider-specific parameters and requirements.

