# Viewpoint Vista: Update Contract

Update a contract

```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/update-contract/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/update-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "__key": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/update-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "__key": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `__key` | object | yes |  |
| `CustRef` | string | no |  |
| `Description` | string | no | Optional. If omitted, it will be defaulted based on Vista defaulting behavior. |
| `Department` | string | no |  |
| `ContractStatus` | number | no | Allowed: 1, 2, 3 |
| `Notes` | string | no | Optional. If omitted, null will be defaulted. |
| `ContractItems[]` | array | no | Not supported by this endpoint: the Trimble contracts "change" action edits the header only and has no ContractItems. Use Update Contract Item to change an item. |
| `Customer` | number | no | Key to ar/customers(CustGroup, Customer). CustGroup will be determined based on JCCo. Optional. If omitted, null will be defaulted. |
| `TaxCode` | string | no |  |
| `__custom_fields` | object | no | Add a property to this object for each user defined field to be set. Property name set to the user defined field name. |
| `MonthClosed` | string | no | Month the contract was closed. Format: YYYY-MM-01. Optional. If omitted, existing value in Vista will remain unchanged. Example: `2026-11-01`. |
| `PayTerms` | string | no | Key to hq/payment_terms(PayTerms). Optional. If omitted, existing value in Vista will remain unchanged. |
| `StartMonth` | string | no | Format: YYYY-MM-01. Optional. If omitted, existing value in Vista will remain unchanged. Example: `2026-11-01`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "operation": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `operation` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/{{credentials.subscriberCode}}/vista/jc/2/data/contracts/actions/change` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contract.md) for the provider-specific parameters and requirements.

