# IRIS KashFlow: Get Supplier by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/iRISKashFlow/actions/get-supplier-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IRIS KashFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iRISKashFlow/actions/get-supplier-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "supplierId": "12473072"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iRISKashFlow/actions/get-supplier-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "supplierId": "12473072"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `supplierId` | number | yes | Default: `12473072`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address1": "string",
      "address2": "string",
      "address3": "string",
      "address4": "string",
      "code": "string",
      "contact": "string",
      "contactFirstName": "Ava",
      "contactLastName": "Chen",
      "contactTitle": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "currencyID": "string",
      "eC": "string",
      "email": "ava@example.com",
      "fax": "string",
      "mobile": "string",
      "name": "Ava Chen",
      "notes": "string",
      "paymentTerms": "string",
      "postCode": "string",
      "supplierID": "string",
      "telephone": "string",
      "tradeBorderType": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address1` | string |  |
| `address2` | string |  |
| `address3` | string |  |
| `address4` | string |  |
| `code` | string |  |
| `contact` | string |  |
| `contactFirstName` | string |  |
| `contactLastName` | string |  |
| `contactTitle` | string |  |
| `created` | date |  |
| `currencyID` | string |  |
| `eC` | string |  |
| `email` | string |  |
| `fax` | string |  |
| `mobile` | string |  |
| `name` | string |  |
| `notes` | string |  |
| `paymentTerms` | string |  |
| `postCode` | string |  |
| `supplierID` | string |  |
| `telephone` | string |  |
| `tradeBorderType` | string |  |
| `updated` | date |  |
| `website` | string |  |

## Native endpoint

Through the native IRIS KashFlow API, this operation is `POST /api/service.asmx` (base URL `https://securedwebapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supplier-by-id.md) for the provider-specific parameters and requirements.

