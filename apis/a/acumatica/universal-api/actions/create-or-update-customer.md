# Acumatica: Create or Update Customer



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/create-or-update-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/create-or-update-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "CustomerName.value": "MindCloud Test Customer"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/create-or-update-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "CustomerName.value": "MindCloud Test Customer"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `CustomerID` | object | no |  |
| `CustomerID.value` | string | no | Unique Acumatica customer identifier. Required if updating an existing customer. Leave blank to create a new customer. Example: `MCTEST001`. |
| `CustomerName` | object | no |  |
| `CustomerClass` | object | no |  |
| `CustomerName.value` | string | yes | Example: `MindCloud Test Customer`. |
| `Status` | object | no |  |
| `CustomerClass.value` | string | no | Example: `DEFAULT`. |
| `Status.value` | string | no | Example: `Active`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `MainContact.DisplayName` | object | no |  |
| `MainContact.Phone2.value` | string | no |  |
| `MainContact.Phone2Type.value` | string | no |  |
| `MainContact.Email` | object | no |  |
| `MainContact.Phone1` | object | no |  |
| `MainContact.Phone1Type` | object | no |  |
| `AccountRef` | object | no |  |
| `MainContact.Phone2` | object | no |  |
| `MainContact` | object | no |  |
| `MainContact.Phone2Type` | object | no |  |
| `MainContact.value` | object | no |  |
| `RestrictVisibilityTo` | object | no |  |
| `MainContact.Address` | object | no |  |
| `AccountRef.value` | string | no |  |
| `RestrictVisibilityTo.value` | string | no | Enter the ID of a Branch, Company or Company Group to restrict visibility to that entity. This setting is not enabled by default. To enable it: - Go to Enable/Disable Features (CS100000) - Under Standard Financials (or Multibranch Support), check whether Customer and Vendor Visibility Restriction is enabled. |
| `MainContact.DisplayName.value` | string | no |  |
| `MainContact.Email.value` | string | no |  |
| `MainContact.Phone1.value` | string | no |  |
| `MainContact.Phone1Type.value` | string | no |  |
| `MainContact.value.value` | string | no |  |
| `MainContact.Address.AddressLine1` | object | no |  |
| `MainContact.Address.AddressLine1.value` | string | no |  |
| `MainContact.Address.AddressLine2` | object | no |  |
| `MainContact.Address.AddressLine2.value` | string | no |  |
| `MainContact.Address.City` | object | no |  |
| `MainContact.Address.City.value` | string | no |  |
| `MainContact.Address.State` | object | no |  |
| `MainContact.Address.State.value` | string | no |  |
| `MainContact.Address.PostalCode` | object | no |  |
| `MainContact.Address.PostalCode.value` | string | no |  |
| `MainContact.Address.Country` | object | no |  |
| `MainContact.Address.Country.value` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "ApplyOverdueCharges": {
        "value": true
      },
      "AutoApplyPayments": {
        "value": true
      },
      "BillingAddressOverride": {
        "value": true
      },
      "BillingContactOverride": {
        "value": true
      },
      "CreatedDateTime": {
        "value": "2026-05-07T12:00:00.000Z"
      },
      "CurrencyID": {
        "value": "string"
      },
      "CustomerClass": {
        "value": "string"
      },
      "CustomerID": {
        "value": "string"
      },
      "CustomerName": {
        "value": "Ava Chen"
      },
      "EnableCurrencyOverride": {
        "value": true
      },
      "EnableRateOverride": {
        "value": true
      },
      "EnableWriteOffs": {
        "value": true
      },
      "id": "string",
      "LastModifiedDateTime": {
        "value": "2026-05-07T12:00:00.000Z"
      },
      "LocationName": {
        "value": "Ava Chen"
      },
      "MultiCurrencyStatements": {
        "value": true
      },
      "note": {
        "value": "string"
      },
      "OrderPriority": {
        "value": 1
      },
      "PrintDunningLetters": {
        "value": true
      },
      "PrintInvoices": {
        "value": true
      },
      "PrintStatements": {
        "value": true
      },
      "ResidentialDelivery": {
        "value": true
      },
      "rowNumber": 1,
      "SaturdayDelivery": {
        "value": true
      },
      "SendDunningLettersbyEmail": {
        "value": true
      },
      "SendInvoicesbyEmail": {
        "value": true
      },
      "SendStatementsbyEmail": {
        "value": true
      },
      "ShippingAddressOverride": {
        "value": true
      },
      "ShippingContactOverride": {
        "value": true
      },
      "ShippingRule": {
        "value": "string"
      },
      "StatementCycleID": {
        "value": "string"
      },
      "StatementType": {
        "value": "string"
      },
      "Status": {
        "value": "string"
      },
      "Terms": {
        "value": "string"
      },
      "WriteOffLimit": {
        "value": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links.files:put` | string |  |
| `_links.self` | string |  |
| `ApplyOverdueCharges.value` | boolean |  |
| `AutoApplyPayments.value` | boolean |  |
| `BillingAddressOverride.value` | boolean |  |
| `BillingContactOverride.value` | boolean |  |
| `CreatedDateTime.value` | date |  |
| `CurrencyID.value` | string |  |
| `CustomerClass.value` | string |  |
| `CustomerID.value` | string |  |
| `CustomerName.value` | string |  |
| `EnableCurrencyOverride.value` | boolean |  |
| `EnableRateOverride.value` | boolean |  |
| `EnableWriteOffs.value` | boolean |  |
| `id` | string |  |
| `LastModifiedDateTime.value` | date |  |
| `LocationName.value` | string |  |
| `MultiCurrencyStatements.value` | boolean |  |
| `note.value` | string |  |
| `OrderPriority.value` | number |  |
| `PrintDunningLetters.value` | boolean |  |
| `PrintInvoices.value` | boolean |  |
| `PrintStatements.value` | boolean |  |
| `ResidentialDelivery.value` | boolean |  |
| `rowNumber` | number |  |
| `SaturdayDelivery.value` | boolean |  |
| `SendDunningLettersbyEmail.value` | boolean |  |
| `SendInvoicesbyEmail.value` | boolean |  |
| `SendStatementsbyEmail.value` | boolean |  |
| `ShippingAddressOverride.value` | boolean |  |
| `ShippingContactOverride.value` | boolean |  |
| `ShippingRule.value` | string |  |
| `StatementCycleID.value` | string |  |
| `StatementType.value` | string |  |
| `Status.value` | string |  |
| `Terms.value` | string |  |
| `WriteOffLimit.value` | number |  |

## Native endpoint

Through the native Acumatica API, this operation is `PUT /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Customer` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-customer.md) for the provider-specific parameters and requirements.

