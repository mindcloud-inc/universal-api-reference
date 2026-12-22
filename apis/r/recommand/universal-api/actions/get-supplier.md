# Recommand: Get Supplier

Retrieves a supplier record from Recommand.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-supplier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-supplier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "supplierid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-supplier/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "supplierid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `supplierid` | string | yes | supplierId parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "supplier": {
        "createdAt": "string",
        "externalId": "string",
        "id": "string",
        "labels": [
          {}
        ],
        "name": "Ava Chen",
        "peppolAddresses": [
          "string"
        ],
        "teamId": "string",
        "updatedAt": "string",
        "vatNumber": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |
| `supplier` | object |  |
| `supplier.createdAt` | string |  |
| `supplier.externalId` | string |  |
| `supplier.id` | string |  |
| `supplier.labels` | array<object> |  |
| `supplier.name` | string |  |
| `supplier.peppolAddresses` | array<string> |  |
| `supplier.teamId` | string |  |
| `supplier.updatedAt` | string |  |
| `supplier.vatNumber` | string |  |

## Native endpoint

Through the native Recommand API, this operation is `GET /api/v1/suppliers/:supplierId` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supplier.md) for the provider-specific parameters and requirements.

