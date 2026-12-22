# Lightspeed Retail POS (X-Series): Get Supplier

Retrieves a supplier from Lightspeed Retail POS (X-Series).

```
POST https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-supplier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightspeed Retail POS (X-Series) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-supplier/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-supplier/run', {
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
| `supplierId` | string | yes | The supplier ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": "string",
      "defaultMarkup": "string",
      "deletedAt": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "source": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact` | string |  |
| `defaultMarkup` | string |  |
| `deletedAt` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `source` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Lightspeed Retail POS (X-Series) API, this operation is `GET /api/2.0/suppliers/:supplier_id` (base URL `https://{{credentials.authorizeRequest.domain_prefix}}.retail.lightspeed.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supplier.md) for the provider-specific parameters and requirements.

