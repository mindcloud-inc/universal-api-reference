# Viewpoint Vista: List AP Invoice Batch Entries



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/list-ap-invoice-batch-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/list-ap-invoice-batch-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/list-ap-invoice-batch-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modifiedUTCSince` | string | no | Enter a UTC timestamp with exactly seven fractional digits, such as 2019-12-11T20:16:58.3419275Z. Results start with the oldest changes. Leave blank to include all cached entries. Example: `2019-12-11T20:16:58.3419275Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addendaTypeId": 1,
      "addressSeq": 1,
      "amount": "string",
      "amount2": "string",
      "amount3": "string",
      "amountType": "string",
      "amtType2": "string",
      "amtType3": "string",
      "aPRef": "string",
      "aPTrans": 1,
      "batchId": 1,
      "batchSeq": 1,
      "batchTransType": "string",
      "chkRev": "string",
      "cMAcct": 1,
      "cMCo": 1,
      "co": 1,
      "description": "string",
      "discDate": "2026-05-07T12:00:00.000Z",
      "dLcode": 1,
      "docName": "Ava Chen",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "employee": 1,
      "enteredBy": "Ava Chen",
      "holdCode": "string",
      "invDate": "2026-05-07T12:00:00.000Z",
      "invId": "string",
      "invTotal": "string",
      "keyID": 1,
      "lineItems": [
        {
          "aPLine": 1,
          "aPTLKeyID": 1,
          "aTOCategory": "string",
          "batchTransType": "string",
          "becm": "string",
          "burUnitCost": "string",
          "component": "string",
          "compType": "string",
          "costCode": "string",
          "description": "string",
          "discount": "string",
          "ecm": "string",
          "eMCo": 1,
          "eMCType": 1,
          "eMGroup": 1,
          "equip": "string",
          "fieldTicket": "string",
          "gLAcct": "string",
          "gLCo": 1,
          "grossAmt": "string",
          "iNCo": 1,
          "itemType": 1,
          "jCCo": 1,
          "jCCType": 1,
          "job": "string",
          "keyID": 1,
          "lineType": 1,
          "loc": "string",
          "material": "string",
          "matlGroup": 1,
          "miscAmt": "string",
          "miscYN": "string",
          "notes": "string",
          "ocApplyLine": 1,
          "ocApplyMth": "string",
          "ocApplyTrans": 1,
          "ocMembershipNbr": "string",
          "ocSchemeID": "string",
          "oldBECM": "string",
          "oldBurUnitCost": "string",
          "oldComponent": "string",
          "oldCompType": "string",
          "oldCostCode": "string",
          "oldDesc": "string",
          "oldDiscount": "string",
          "oldECM": "string",
          "oldEMCo": 1,
          "oldEMCType": 1,
          "oldEMGroup": 1,
          "oldEquip": "string",
          "oldFieldTicket": "string",
          "oldGLAcct": "string",
          "oldGLCo": 1,
          "oldGrossAmt": "string",
          "oldINCo": 1,
          "oldItemType": 1,
          "oldJCCo": 1,
          "oldJCCType": 1,
          "oldJob": "string",
          "oldLineType": 1,
          "oldLoc": "string",
          "oldMaterial": "string",
          "oldMatlGroup": 1,
          "oldMiscAmt": "string",
          "oldMiscYN": "string",
          "oldPayCategory": 1,
          "oldPayType": 1,
          "oldPhase": "string",
          "oldPhaseGroup": 1,
          "oldPO": "string",
          "oldPOItem": 1,
          "oldPOItemLine": 1,
          "oldRetainage": "string",
          "oldScope": 1,
          "oldSL": "string",
          "oldSLItem": 1,
          "oldSMCo": 1,
          "oldSMCostType": 1,
          "oldSMJCCostType": 1,
          "oldSMPhase": "string",
          "oldSMPhaseGroup": 1,
          "oldSMStandardItem": "string",
          "oldSMTaxLiability": "string",
          "oldSMWorkOrder": 1,
          "oldSubjToOnCostYN": "string",
          "oldSupplier": 1,
          "oldTaxAmt": "string",
          "oldTaxBasis": "string",
          "oldTaxCode": "string",
          "oldTaxGroup": 1,
          "oldTaxJCCType": "string",
          "oldTaxPhase": "string",
          "oldTaxType": 1,
          "oldUM": "string",
          "oldUnitCost": "string",
          "oldUnits": "string",
          "oldVendorGroup": 1,
          "oldWO": "string",
          "oldWOItem": 1,
          "paidYN": "string",
          "payCategory": 1,
          "payType": 1,
          "phase": "string",
          "phaseGroup": 1,
          "po": "string",
          "pOItem": 1,
          "pOItemLine": 1,
          "pOPayTypeYN": "string",
          "receiver#": "string",
          "retainage": "string",
          "scope": 1,
          "sl": "string",
          "sLDetailKeyID": 1,
          "sLItem": 1,
          "sLKeyID": 1,
          "sMChange": "string",
          "sMCo": 1,
          "sMCostType": 1,
          "sMJCCostType": 1,
          "sMPhase": "string",
          "sMPhaseGroup": 1,
          "sMStandardItem": "string",
          "sMTaxLiability": "string",
          "sMWorkOrder": 1,
          "subjToOnCostYN": "string",
          "supplier": 1,
          "taxAmt": "string",
          "taxBasis": "string",
          "taxCode": "string",
          "taxGroup": 1,
          "taxJCCType": "string",
          "taxPhase": "string",
          "taxType": 1,
          "um": "string",
          "uniqueAttchID": "string",
          "unitCost": "string",
          "units": "string",
          "vendorGroup": 1,
          "wo": "string",
          "wOItem": 1
        }
      ],
      "ModifiedUTC": "2026-05-07T12:00:00.000Z",
      "mSCo": 1,
      "mSInv": "string",
      "mth": "2026-05-07T12:00:00.000Z",
      "notes": "string",
      "old1099Box": 1,
      "old1099Type": "string",
      "old1099YN": "string",
      "oldAddendaTypeId": 1,
      "oldAddressSeq": 1,
      "oldAmount": "string",
      "oldAmount2": "string",
      "oldAmount3": "string",
      "oldAmountType": "string",
      "oldAmtType2": "string",
      "oldAmtType3": "string",
      "oldAPRef": "string",
      "oldCMAcct": 1,
      "oldCMCo": 1,
      "oldDesc": "string",
      "oldDiscDate": "2026-05-07T12:00:00.000Z",
      "oldDLcode": 1,
      "oldDocName": "Ava Chen",
      "oldDueDate": "2026-05-07T12:00:00.000Z",
      "oldEmployee": 1,
      "oldHoldCode": "string",
      "oldInvDate": "2026-05-07T12:00:00.000Z",
      "oldInvTotal": "string",
      "oldPayAddInfo": "string",
      "oldPayAddress": "string",
      "oldPayCity": "Ava Chen",
      "oldPayControl": "string",
      "oldPayCountry": "string",
      "oldPayMethod": "string",
      "oldPayName": "Ava Chen",
      "oldPayOverrideYN": "string",
      "oldPayState": "string",
      "oldPayZip": "string",
      "oldPRCo": 1,
      "oldPrePaidChk": "string",
      "oldPrePaidDate": "2026-05-07T12:00:00.000Z",
      "oldPrePaidMth": "2026-05-07T12:00:00.000Z",
      "oldPrePaidProcYN": "string",
      "oldPrePaidSeq": 1,
      "oldPrePaidYN": "string",
      "oldSeparatePayYN": "string",
      "oldTaxFormCode": "string",
      "oldTaxPeriodEndDate": "2026-05-07T12:00:00.000Z",
      "oldVendor": 1,
      "oldVendorGroup": 1,
      "paidYN": "string",
      "payAddInfo": "string",
      "payAddress": "string",
      "payCity": "Ava Chen",
      "payControl": "string",
      "payCountry": "string",
      "payMethod": "string",
      "payName": "Ava Chen",
      "payOverrideYN": "string",
      "payState": "string",
      "payZip": "string",
      "pRCo": 1,
      "prePaidChk": "string",
      "prePaidDate": "2026-05-07T12:00:00.000Z",
      "prePaidEFTSeq": "string",
      "prePaidMth": "2026-05-07T12:00:00.000Z",
      "prePaidProcYN": "string",
      "prePaidSeq": 1,
      "prePaidYN": "string",
      "RyvitKeys": [
        "string"
      ],
      "separatePayYN": "string",
      "sLKeyID": 1,
      "taxFormCode": "string",
      "taxPeriodEndDate": "2026-05-07T12:00:00.000Z",
      "uIMth": "2026-05-07T12:00:00.000Z",
      "uISeq": 1,
      "uniqueAttchID": "string",
      "v1099Box": 1,
      "v1099Type": "string",
      "v1099yn": "string",
      "vendor": 1,
      "vendorGroup": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addendaTypeId` | number |  |
| `addressSeq` | number |  |
| `amount` | string |  |
| `amount2` | string |  |
| `amount3` | string |  |
| `amountType` | string |  |
| `amtType2` | string |  |
| `amtType3` | string |  |
| `aPRef` | string |  |
| `aPTrans` | number |  |
| `batchId` | number |  |
| `batchSeq` | number |  |
| `batchTransType` | string |  |
| `chkRev` | string |  |
| `cMAcct` | number |  |
| `cMCo` | number |  |
| `co` | number |  |
| `description` | string |  |
| `discDate` | date |  |
| `dLcode` | number |  |
| `docName` | string |  |
| `dueDate` | date |  |
| `employee` | number |  |
| `enteredBy` | string |  |
| `holdCode` | string |  |
| `invDate` | date |  |
| `invId` | string |  |
| `invTotal` | string |  |
| `keyID` | number |  |
| `lineItems` | array<object> |  |
| `lineItems[].aPLine` | number |  |
| `lineItems[].aPTLKeyID` | number |  |
| `lineItems[].aTOCategory` | string |  |
| `lineItems[].batchTransType` | string |  |
| `lineItems[].becm` | string |  |
| `lineItems[].burUnitCost` | string |  |
| `lineItems[].component` | string |  |
| `lineItems[].compType` | string |  |
| `lineItems[].costCode` | string |  |
| `lineItems[].description` | string |  |
| `lineItems[].discount` | string |  |
| `lineItems[].ecm` | string |  |
| `lineItems[].eMCo` | number |  |
| `lineItems[].eMCType` | number |  |
| `lineItems[].eMGroup` | number |  |
| `lineItems[].equip` | string |  |
| `lineItems[].fieldTicket` | string |  |
| `lineItems[].gLAcct` | string |  |
| `lineItems[].gLCo` | number |  |
| `lineItems[].grossAmt` | string |  |
| `lineItems[].iNCo` | number |  |
| `lineItems[].itemType` | number |  |
| `lineItems[].jCCo` | number |  |
| `lineItems[].jCCType` | number |  |
| `lineItems[].job` | string |  |
| `lineItems[].keyID` | number |  |
| `lineItems[].lineType` | number |  |
| `lineItems[].loc` | string |  |
| `lineItems[].material` | string |  |
| `lineItems[].matlGroup` | number |  |
| `lineItems[].miscAmt` | string |  |
| `lineItems[].miscYN` | string |  |
| `lineItems[].notes` | string |  |
| `lineItems[].ocApplyLine` | number |  |
| `lineItems[].ocApplyMth` | string |  |
| `lineItems[].ocApplyTrans` | number |  |
| `lineItems[].ocMembershipNbr` | string |  |
| `lineItems[].ocSchemeID` | string |  |
| `lineItems[].oldBECM` | string |  |
| `lineItems[].oldBurUnitCost` | string |  |
| `lineItems[].oldComponent` | string |  |
| `lineItems[].oldCompType` | string |  |
| `lineItems[].oldCostCode` | string |  |
| `lineItems[].oldDesc` | string |  |
| `lineItems[].oldDiscount` | string |  |
| `lineItems[].oldECM` | string |  |
| `lineItems[].oldEMCo` | number |  |
| `lineItems[].oldEMCType` | number |  |
| `lineItems[].oldEMGroup` | number |  |
| `lineItems[].oldEquip` | string |  |
| `lineItems[].oldFieldTicket` | string |  |
| `lineItems[].oldGLAcct` | string |  |
| `lineItems[].oldGLCo` | number |  |
| `lineItems[].oldGrossAmt` | string |  |
| `lineItems[].oldINCo` | number |  |
| `lineItems[].oldItemType` | number |  |
| `lineItems[].oldJCCo` | number |  |
| `lineItems[].oldJCCType` | number |  |
| `lineItems[].oldJob` | string |  |
| `lineItems[].oldLineType` | number |  |
| `lineItems[].oldLoc` | string |  |
| `lineItems[].oldMaterial` | string |  |
| `lineItems[].oldMatlGroup` | number |  |
| `lineItems[].oldMiscAmt` | string |  |
| `lineItems[].oldMiscYN` | string |  |
| `lineItems[].oldPayCategory` | number |  |
| `lineItems[].oldPayType` | number |  |
| `lineItems[].oldPhase` | string |  |
| `lineItems[].oldPhaseGroup` | number |  |
| `lineItems[].oldPO` | string |  |
| `lineItems[].oldPOItem` | number |  |
| `lineItems[].oldPOItemLine` | number |  |
| `lineItems[].oldRetainage` | string |  |
| `lineItems[].oldScope` | number |  |
| `lineItems[].oldSL` | string |  |
| `lineItems[].oldSLItem` | number |  |
| `lineItems[].oldSMCo` | number |  |
| `lineItems[].oldSMCostType` | number |  |
| `lineItems[].oldSMJCCostType` | number |  |
| `lineItems[].oldSMPhase` | string |  |
| `lineItems[].oldSMPhaseGroup` | number |  |
| `lineItems[].oldSMStandardItem` | string |  |
| `lineItems[].oldSMTaxLiability` | string |  |
| `lineItems[].oldSMWorkOrder` | number |  |
| `lineItems[].oldSubjToOnCostYN` | string |  |
| `lineItems[].oldSupplier` | number |  |
| `lineItems[].oldTaxAmt` | string |  |
| `lineItems[].oldTaxBasis` | string |  |
| `lineItems[].oldTaxCode` | string |  |
| `lineItems[].oldTaxGroup` | number |  |
| `lineItems[].oldTaxJCCType` | string |  |
| `lineItems[].oldTaxPhase` | string |  |
| `lineItems[].oldTaxType` | number |  |
| `lineItems[].oldUM` | string |  |
| `lineItems[].oldUnitCost` | string |  |
| `lineItems[].oldUnits` | string |  |
| `lineItems[].oldVendorGroup` | number |  |
| `lineItems[].oldWO` | string |  |
| `lineItems[].oldWOItem` | number |  |
| `lineItems[].paidYN` | string |  |
| `lineItems[].payCategory` | number |  |
| `lineItems[].payType` | number |  |
| `lineItems[].phase` | string |  |
| `lineItems[].phaseGroup` | number |  |
| `lineItems[].po` | string |  |
| `lineItems[].pOItem` | number |  |
| `lineItems[].pOItemLine` | number |  |
| `lineItems[].pOPayTypeYN` | string |  |
| `lineItems[].receiver#` | string |  |
| `lineItems[].retainage` | string |  |
| `lineItems[].scope` | number |  |
| `lineItems[].sl` | string |  |
| `lineItems[].sLDetailKeyID` | number |  |
| `lineItems[].sLItem` | number |  |
| `lineItems[].sLKeyID` | number |  |
| `lineItems[].sMChange` | string |  |
| `lineItems[].sMCo` | number |  |
| `lineItems[].sMCostType` | number |  |
| `lineItems[].sMJCCostType` | number |  |
| `lineItems[].sMPhase` | string |  |
| `lineItems[].sMPhaseGroup` | number |  |
| `lineItems[].sMStandardItem` | string |  |
| `lineItems[].sMTaxLiability` | string |  |
| `lineItems[].sMWorkOrder` | number |  |
| `lineItems[].subjToOnCostYN` | string |  |
| `lineItems[].supplier` | number |  |
| `lineItems[].taxAmt` | string |  |
| `lineItems[].taxBasis` | string |  |
| `lineItems[].taxCode` | string |  |
| `lineItems[].taxGroup` | number |  |
| `lineItems[].taxJCCType` | string |  |
| `lineItems[].taxPhase` | string |  |
| `lineItems[].taxType` | number |  |
| `lineItems[].um` | string |  |
| `lineItems[].uniqueAttchID` | string |  |
| `lineItems[].unitCost` | string |  |
| `lineItems[].units` | string |  |
| `lineItems[].vendorGroup` | number |  |
| `lineItems[].wo` | string |  |
| `lineItems[].wOItem` | number |  |
| `ModifiedUTC` | date |  |
| `mSCo` | number |  |
| `mSInv` | string |  |
| `mth` | date |  |
| `notes` | string |  |
| `old1099Box` | number |  |
| `old1099Type` | string |  |
| `old1099YN` | string |  |
| `oldAddendaTypeId` | number |  |
| `oldAddressSeq` | number |  |
| `oldAmount` | string |  |
| `oldAmount2` | string |  |
| `oldAmount3` | string |  |
| `oldAmountType` | string |  |
| `oldAmtType2` | string |  |
| `oldAmtType3` | string |  |
| `oldAPRef` | string |  |
| `oldCMAcct` | number |  |
| `oldCMCo` | number |  |
| `oldDesc` | string |  |
| `oldDiscDate` | date |  |
| `oldDLcode` | number |  |
| `oldDocName` | string |  |
| `oldDueDate` | date |  |
| `oldEmployee` | number |  |
| `oldHoldCode` | string |  |
| `oldInvDate` | date |  |
| `oldInvTotal` | string |  |
| `oldPayAddInfo` | string |  |
| `oldPayAddress` | string |  |
| `oldPayCity` | string |  |
| `oldPayControl` | string |  |
| `oldPayCountry` | string |  |
| `oldPayMethod` | string |  |
| `oldPayName` | string |  |
| `oldPayOverrideYN` | string |  |
| `oldPayState` | string |  |
| `oldPayZip` | string |  |
| `oldPRCo` | number |  |
| `oldPrePaidChk` | string |  |
| `oldPrePaidDate` | date |  |
| `oldPrePaidMth` | date |  |
| `oldPrePaidProcYN` | string |  |
| `oldPrePaidSeq` | number |  |
| `oldPrePaidYN` | string |  |
| `oldSeparatePayYN` | string |  |
| `oldTaxFormCode` | string |  |
| `oldTaxPeriodEndDate` | date |  |
| `oldVendor` | number |  |
| `oldVendorGroup` | number |  |
| `paidYN` | string |  |
| `payAddInfo` | string |  |
| `payAddress` | string |  |
| `payCity` | string |  |
| `payControl` | string |  |
| `payCountry` | string |  |
| `payMethod` | string |  |
| `payName` | string |  |
| `payOverrideYN` | string |  |
| `payState` | string |  |
| `payZip` | string |  |
| `pRCo` | number |  |
| `prePaidChk` | string |  |
| `prePaidDate` | date |  |
| `prePaidEFTSeq` | string |  |
| `prePaidMth` | date |  |
| `prePaidProcYN` | string |  |
| `prePaidSeq` | number |  |
| `prePaidYN` | string |  |
| `RyvitKeys` | array<string> |  |
| `separatePayYN` | string |  |
| `sLKeyID` | number |  |
| `taxFormCode` | string |  |
| `taxPeriodEndDate` | date |  |
| `uIMth` | date |  |
| `uISeq` | number |  |
| `uniqueAttchID` | string |  |
| `v1099Box` | number |  |
| `v1099Type` | string |  |
| `v1099yn` | string |  |
| `vendor` | number |  |
| `vendorGroup` | number |  |

## Native endpoint

Through the native Viewpoint Vista API, this operation is `GET v1/direct/subscribers/:subscriber_code/vista/ap/2/data/inv_batch_entries/cache` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ap-invoice-batch-entries.md) for the provider-specific parameters and requirements.

