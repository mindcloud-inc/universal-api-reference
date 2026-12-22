# ServiceTitan: Get Tax Zones

Retrieves tax zones from ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-tax-zones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-tax-zones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-tax-zones/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "color": 1,
      "createdOn": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isMultipleTaxZone": true,
      "isTaxRateSeparated": true,
      "modifiedOn": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "rates": [
        {
          "id": 1,
          "salesTaxItem": "string",
          "taxBaseType": [
            "string"
          ],
          "taxName": "Ava Chen",
          "taxRate": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `color` | number |  |
| `createdOn` | date |  |
| `id` | number |  |
| `isMultipleTaxZone` | boolean |  |
| `isTaxRateSeparated` | boolean |  |
| `modifiedOn` | date |  |
| `name` | string |  |
| `rates[].id` | number |  |
| `rates[].salesTaxItem` | string |  |
| `rates[].taxBaseType[]` | string |  |
| `rates[].taxName` | string |  |
| `rates[].taxRate` | number |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET accounting/v2/tenant/{{credentials.tenant}}/tax-zones` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tax-zones.md) for the provider-specific parameters and requirements.

