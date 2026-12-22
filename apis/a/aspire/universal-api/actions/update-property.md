# Aspire: Update Property

Updates a Property in Aspire

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/update-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/update-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "PropertyID": 1,
    "PropertyName": "Ava Chen",
    "BranchID": 1,
    "PaymentTermsID": 1,
    "PropertyStatusID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/update-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "PropertyID": 1,
      "PropertyName": "Ava Chen",
      "BranchID": 1,
      "PaymentTermsID": 1,
      "PropertyStatusID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `PropertyID` | list<number> | yes |  |
| `PropertyName` | string | yes |  |
| `PrimaryContactID` | list<number> | no |  |
| `Billing Contact ID` | list<number> | no |  |
| `BranchID` | list<number> | yes |  |
| `AccountOwnerContactID` | list<number> | no |  |
| `TaxJurisdictionID` | list<number> | no |  |
| `PaymentTermsID` | list<number> | yes |  |
| `PropertyStatusID` | list<number> | yes |  |
| `StateProvinceCode` | string | no |  |
| `AddressLine1` | string | no |  |
| `Address Line 2` | string | no |  |
| `City` | string | no |  |
| `ZipCode` | string | no |  |
| `active` | boolean | no |  |
| `ProductionNote` | string | no |  |
| `Note` | string | no |  |
| `PropertyNameAbr` | string | no |  |
| `CountyID` | number | no |  |
| `GEOPerimeter` | number | no |  |
| `SequenceNumber` | string | no |  |
| `Budget` | number | no |  |
| `SeparateInvoices` | boolean | no |  |
| `EmailInvoiceFlag` | boolean | no |  |
| `UpdateBranchReference` | boolean | no |  |
| `IndustryID` | number | no |  |
| `LeadSourceID` | number | no |  |
| `CompetitorID` | number | no |  |
| `PropertyGroupID` | list<number> | no |  |
| `Note` | string | no |  |
| `SnowNote` | string | no |  |
| `CollectionNotes` | string | no |  |
| `IntegrationID` | string | no |  |
| `PropertyTypeID` | list<number> | no |  |
| `productionManagerContactID` | list<number> | no |  |
| `PropertyTags` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | number |  |

## Native endpoint

Through the native Aspire API, this operation is `PUT Properties` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-property.md) for the provider-specific parameters and requirements.

