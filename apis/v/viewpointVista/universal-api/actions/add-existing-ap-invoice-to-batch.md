# Viewpoint Vista: Add Existing AP Invoice to Batch



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-existing-ap-invoice-to-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-existing-ap-invoice-to-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": 1,
    "invoiceKey": {},
    "lineItems[].transType": "Add"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-existing-ap-invoice-to-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": 1,
      "invoiceKey": {},
      "lineItems[].transType": "Add"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | number | yes | ID of the AP batch that will receive the existing invoice. |
| `invoiceKey` | object | yes | Use Key ID alone or provide AP Company, Month and AP Transaction together. The invoice company and month must match the batch. |
| `invoiceKey.apCo` | number | no | Required with Month and AP Transaction. Must match the batch company. |
| `invoiceKey.mth` | string | no | Use the invoice month matching the batch when identifying the invoice by transaction. |
| `invoiceKey.apTrans` | number | no | Provide with AP Company and Month instead of Key ID. |
| `invoiceKey.keyId` | number | no | Use this invoice ID alone. Omit AP Company, Month and AP Transaction. |
| `vendor` | number | no | Vendor number in the vendor group for the invoice company. |
| `apRef` | string | no | Invoice reference, up to 30 characters. |
| `description` | string | no |  |
| `invDate` | string | no | Use YYYY-MM-DD. Example: `YYYY-MM-DD`. |
| `discDate` | string | no | Use YYYY-MM-DD. Example: `YYYY-MM-DD`. |
| `dueDate` | string | no | Use YYYY-MM-DD. Example: `YYYY-MM-DD`. |
| `invTotal` | string | no | Enter a decimal string with up to ten digits before the decimal point and two after it. Example: `125.00`. |
| `paymentOverride.eftAddenda.addendaTypeId` | list<number> | no | Select the addenda type and supply only the fields for that type. One of: `1`, `2`, `3`. |
| `notes` | string | no |  |
| `lineItems[]` | array<object> | no | Supply at least one line if included. Use Replace to change the line type while retaining the AP line number. |
| `lineItems[].transType` | list<string> | yes | Select the operation for this line. Remove takes only the transaction type and AP line number. One of: `Add`, `Change`, `Remove`, `Replace`. |
| `lineItems[].apLine` | number | no | Identify an existing line for Change, Replace or Remove. Omit for Add to assign the next available number. |
| `lineItems[].lineType` | list<number> | no | Required for Add, Replace and Change. Omit for Remove. One of: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`. |
| `lineItems[].jcCo` | number | no |  |
| `lineItems[].job` | string | no |  |
| `lineItems[].phase` | string | no |  |
| `lineItems[].material` | string | no |  |
| `lineItems[].amount` | object | no | For Add and Replace, include Gross Amount. Other fields depend on the line type. |
| `lineItems[].amount.grossAmt` | string | no | Required for Add and Replace. Example: `125.00`. |
| `lineItems[].inCo` | number | no |  |
| `lineItems[].loc` | string | no |  |
| `lineItems[].emCo` | number | no |  |
| `lineItems[].equip` | string | no |  |
| `lineItems[].costCode` | string | no |  |
| `lineItems[].emCType` | number | no |  |
| `lineItems[].wo` | string | no |  |
| `lineItems[].woItem` | number | no |  |
| `lineItems[].po` | string | no |  |
| `lineItems[].poItem` | number | no |  |
| `lineItems[].sl` | string | no |  |
| `lineItems[].slItem` | number | no |  |
| `lineItems[].smCo` | number | no |  |
| `lineItems[].smWorkOrder` | number | no |  |
| `lineItems[].scope` | number | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentOverride` | object | no |  |
| `paymentOverride.holdCode` | string | no |  |
| `paymentOverride.payControl` | string | no | Groups invoices during payment processing. |
| `paymentOverride.payMethod` | list<string> | no | One of: `C`, `E`, `S`. |
| `paymentOverride.cmAcct` | number | no |  |
| `paymentOverride.separatePayYn` | list<string> | no | Select No for credit service payments. One of: `N`, `Y`. |
| `paymentOverride.info1099` | object | no |  |
| `paymentOverride.info1099.v1099Yn` | list<string> | no | One of: `N`, `Y`. |
| `paymentOverride.info1099.v1099Type` | string | no |  |
| `paymentOverride.info1099.v1099Box` | number | no |  |
| `paymentOverride.prepaid` | object | no | For EFT or credit service payments, omit this object or set the indicator to No and leave the other fields null. |
| `paymentOverride.prepaid.prePaidYn` | list<string> | no | One of: `N`, `Y`. |
| `paymentOverride.prepaid.prePaidMth` | string | no | Use YYYY-MM-01 for the prepaid month. Example: `YYYY-MM-01`. |
| `paymentOverride.prepaid.prePaidDate` | string | no | Use YYYY-MM-DD. Example: `YYYY-MM-DD`. |
| `paymentOverride.prepaid.prePaidChk` | string | no |  |
| `paymentOverride.eftAddenda` | object | no | Only available for EFT payments. |
| `paymentOverride.eftAddenda.taxFormCode` | string | no |  |
| `paymentOverride.eftAddenda.taxPeriodEndDate` | string | no | Use YYYY-MM-DD. Example: `YYYY-MM-DD`. |
| `paymentOverride.eftAddenda.amountType` | string | no |  |
| `paymentOverride.eftAddenda.amount` | string | no |  |
| `paymentOverride.eftAddenda.amtType2` | string | no |  |
| `paymentOverride.eftAddenda.amount2` | string | no |  |
| `paymentOverride.eftAddenda.amtType3` | string | no |  |
| `paymentOverride.eftAddenda.amount3` | string | no |  |
| `paymentOverride.eftAddenda.prCo` | number | no |  |
| `paymentOverride.eftAddenda.employee` | number | no |  |
| `paymentOverride.eftAddenda.dlCode` | number | no |  |
| `addressOverride` | object | no | Provide an address sequence or enter the payee address fields. Use only one method. |
| `addressOverride.addressSeq` | number | no | Sequence of an additional address on the vendor record. |
| `addressOverride.payName` | string | no |  |
| `addressOverride.payAddInfo` | string | no |  |
| `addressOverride.payAddress` | string | no |  |
| `addressOverride.payCity` | string | no |  |
| `addressOverride.payState` | string | no |  |
| `addressOverride.payZip` | string | no |  |
| `addressOverride.payCountry` | string | no |  |
| `customFields` | object | no | Map Vista user-defined field names starting with ud to their values. |
| `disableValidation` | boolean | no | Set to true only if you intend to bypass Vista validations. |
| `lineItems[].description` | string | no |  |
| `lineItems[].jcCType` | number | no |  |
| `lineItems[].glAcct` | string | no |  |
| `lineItems[].payCategory` | number | no |  |
| `lineItems[].payType` | number | no |  |
| `lineItems[].amount.um` | string | no |  |
| `lineItems[].amount.units` | string | no |  |
| `lineItems[].amount.unitCost` | string | no |  |
| `lineItems[].amount.ecm` | list<string> | no | One of: `C`, `E`, `M`. |
| `lineItems[].amount.miscAmt` | string | no |  |
| `lineItems[].amount.miscYn` | list<string> | no | Include miscellaneous charges in the invoice total. One of: `N`, `Y`. |
| `lineItems[].retainage` | string | no |  |
| `lineItems[].discount` | string | no |  |
| `lineItems[].tax` | object | no |  |
| `lineItems[].tax.taxType` | list<number> | no | One of: `1`, `2`, `3`. |
| `lineItems[].tax.taxCode` | string | no |  |
| `lineItems[].tax.taxBasis` | string | no |  |
| `lineItems[].tax.taxAmt` | string | no |  |
| `lineItems[].supplier` | number | no |  |
| `lineItems[].notes` | string | no |  |
| `lineItems[].customFields` | object | no | Map Vista user-defined field names starting with ud to their values. |
| `lineItems[].glCo` | number | no |  |
| `lineItems[].compType` | string | no |  |
| `lineItems[].component` | string | no |  |
| `lineItems[].poItemLine` | number | no |  |
| `lineItems[].smCostType` | number | no |  |
| `lineItems[].batchTransType` | list<string> | no | Applies to changes on supported line types. One of: `C`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/:subscriber_code/vista/ap/2/data/inv_batch_entries/actions/add_change` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-existing-ap-invoice-to-batch.md) for the provider-specific parameters and requirements.

