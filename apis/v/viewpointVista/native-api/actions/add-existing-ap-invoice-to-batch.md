# Add Existing AP Invoice to Batch with Viewpoint Vista

## Endpoint

- **Method:** `POST`
- **Path:** `v1/direct/subscribers/:subscriber_code/vista/ap/2/data/inv_batch_entries/actions/add_change`
- **Base URL:** `https://api.xchange.trimble.com/connect/`
- **API:** REST
- **Official documentation:** [Add Existing AP Invoice to Batch](https://direct-api.xchange.trimble.com/reference/post-directsubscriberssubscriber_codevistaap2datainv_batch_entriesactionsadd_change)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `BatchId` | body | `number` | yes | ID of the AP batch that will receive the existing invoice. |
| `__invoices_key` | body | `object` | yes | Use Key ID alone or provide AP Company, Month and AP Transaction together. The invoice company and month must match the batch. |
| `__invoices_key.APCo` | body | `number` | no | Required with Month and AP Transaction. Must match the batch company. |
| `__invoices_key.Mth` | body | `string` | no | Use the invoice month matching the batch when identifying the invoice by transaction. |
| `__invoices_key.APTrans` | body | `number` | no | Provide with AP Company and Month instead of Key ID. |
| `__invoices_key.KeyID` | body | `number` | no | Use this invoice ID alone. Omit AP Company, Month and AP Transaction. |
| `Vendor` | body | `number` | no | Vendor number in the vendor group for the invoice company. |
| `APRef` | body | `string` | no | Invoice reference, up to 30 characters. Maximum length: 30. |
| `Description` | body | `string` | no | Maximum length: 30. |
| `InvDate` | body | `string` | no | Use YYYY-MM-DD. |
| `DiscDate` | body | `string` | no | Use YYYY-MM-DD. |
| `DueDate` | body | `string` | no | Use YYYY-MM-DD. |
| `InvTotal` | body | `string` | no | Enter a decimal string with up to ten digits before the decimal point and two after it. |
| `PaymentOverride` | body | `object` | no | — |
| `PaymentOverride.HoldCode` | body | `string` | no | Maximum length: 10. |
| `PaymentOverride.PayControl` | body | `string` | no | Groups invoices during payment processing. Maximum length: 10. |
| `PaymentOverride.PayMethod` | body | `list<string>` | no | Accepted values: `C`, `E`, `S`. Maximum length: 1. |
| `PaymentOverride.CMAcct` | body | `number` | no | — |
| `PaymentOverride.SeparatePayYN` | body | `list<string>` | no | Select No for credit service payments. Accepted values: `N`, `Y`. |
| `PaymentOverride.1099Info` | body | `object` | no | — |
| `PaymentOverride.1099Info.V1099YN` | body | `list<string>` | no | Accepted values: `N`, `Y`. |
| `PaymentOverride.1099Info.V1099Type` | body | `string` | no | Maximum length: 10. |
| `PaymentOverride.1099Info.V1099Box` | body | `number` | no | — |
| `PaymentOverride.Prepaid` | body | `object` | no | For EFT or credit service payments, omit this object or set the indicator to No and leave the other fields null. |
| `PaymentOverride.Prepaid.PrePaidYN` | body | `list<string>` | no | Accepted values: `N`, `Y`. |
| `PaymentOverride.Prepaid.PrePaidMth` | body | `string` | no | Use YYYY-MM-01 for the prepaid month. |
| `PaymentOverride.Prepaid.PrePaidDate` | body | `string` | no | Use YYYY-MM-DD. |
| `PaymentOverride.Prepaid.PrePaidChk` | body | `string` | no | Maximum length: 10. |
| `PaymentOverride.EFTAddenda` | body | `object` | no | Only available for EFT payments. |
| `PaymentOverride.EFTAddenda.AddendaTypeId` | body | `list<number>` | no | Select the addenda type and supply only the fields for that type. Accepted values: `1`, `2`, `3`. |
| `PaymentOverride.EFTAddenda.TaxFormCode` | body | `string` | no | Maximum length: 10. |
| `PaymentOverride.EFTAddenda.TaxPeriodEndDate` | body | `string` | no | Use YYYY-MM-DD. |
| `PaymentOverride.EFTAddenda.AmountType` | body | `string` | no | Maximum length: 10. |
| `PaymentOverride.EFTAddenda.Amount` | body | `string` | no | — |
| `PaymentOverride.EFTAddenda.AmtType2` | body | `string` | no | Maximum length: 10. |
| `PaymentOverride.EFTAddenda.Amount2` | body | `string` | no | — |
| `PaymentOverride.EFTAddenda.AmtType3` | body | `string` | no | Maximum length: 10. |
| `PaymentOverride.EFTAddenda.Amount3` | body | `string` | no | — |
| `PaymentOverride.EFTAddenda.PRCo` | body | `number` | no | — |
| `PaymentOverride.EFTAddenda.Employee` | body | `number` | no | — |
| `PaymentOverride.EFTAddenda.DLcode` | body | `number` | no | — |
| `AddressOverride` | body | `object` | no | Provide an address sequence or enter the payee address fields. Use only one method. |
| `AddressOverride.AddressSeq` | body | `number` | no | Sequence of an additional address on the vendor record. |
| `AddressOverride.PayName` | body | `string` | no | Maximum length: 80. |
| `AddressOverride.PayAddInfo` | body | `string` | no | Maximum length: 60. |
| `AddressOverride.PayAddress` | body | `string` | no | Maximum length: 60. |
| `AddressOverride.PayCity` | body | `string` | no | Maximum length: 30. |
| `AddressOverride.PayState` | body | `string` | no | Maximum length: 4. |
| `AddressOverride.PayZip` | body | `string` | no | Maximum length: 12. |
| `AddressOverride.PayCountry` | body | `string` | no | Maximum length: 2. |
| `Notes` | body | `string` | no | — |
| `__custom_fields` | body | `object` | no | Map Vista user-defined field names starting with ud to their values. |
| `__disable_validation` | body | `boolean` | no | Set to true only if you intend to bypass Vista validations. |
| `LineItems[]` | body | `array<object>` | no | Supply at least one line if included. Use Replace to change the line type while retaining the AP line number. |
| `LineItems[].__TransType` | body | `list<string>` | yes | Select the operation for this line. Remove takes only the transaction type and AP line number. Accepted values: `Add`, `Change`, `Remove`, `Replace`. |
| `LineItems[].APLine` | body | `number` | no | Identify an existing line for Change, Replace or Remove. Omit for Add to assign the next available number. |
| `LineItems[].LineType` | body | `list<number>` | no | Required for Add, Replace and Change. Omit for Remove. Accepted values: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`. |
| `LineItems[].Description` | body | `string` | no | Maximum length: 30. |
| `LineItems[].JCCo` | body | `number` | no | — |
| `LineItems[].Job` | body | `string` | no | Maximum length: 10. |
| `LineItems[].Phase` | body | `string` | no | Maximum length: 20. |
| `LineItems[].JCCType` | body | `number` | no | — |
| `LineItems[].GLAcct` | body | `string` | no | Maximum length: 20. |
| `LineItems[].Material` | body | `string` | no | Maximum length: 20. |
| `LineItems[].PayCategory` | body | `number` | no | — |
| `LineItems[].PayType` | body | `number` | no | — |
| `LineItems[].Amount` | body | `object` | no | For Add and Replace, include Gross Amount. Other fields depend on the line type. |
| `LineItems[].Amount.UM` | body | `string` | no | Maximum length: 3. |
| `LineItems[].Amount.Units` | body | `string` | no | — |
| `LineItems[].Amount.UnitCost` | body | `string` | no | — |
| `LineItems[].Amount.ECM` | body | `list<string>` | no | Accepted values: `C`, `E`, `M`. Maximum length: 1. |
| `LineItems[].Amount.GrossAmt` | body | `string` | no | Required for Add and Replace. |
| `LineItems[].Amount.MiscAmt` | body | `string` | no | — |
| `LineItems[].Amount.MiscYN` | body | `list<string>` | no | Include miscellaneous charges in the invoice total. Accepted values: `N`, `Y`. |
| `LineItems[].Retainage` | body | `string` | no | — |
| `LineItems[].Discount` | body | `string` | no | — |
| `LineItems[].Tax` | body | `object` | no | — |
| `LineItems[].Tax.TaxType` | body | `list<number>` | no | Accepted values: `1`, `2`, `3`. |
| `LineItems[].Tax.TaxCode` | body | `string` | no | Maximum length: 10. |
| `LineItems[].Tax.TaxBasis` | body | `string` | no | — |
| `LineItems[].Tax.TaxAmt` | body | `string` | no | — |
| `LineItems[].Supplier` | body | `number` | no | — |
| `LineItems[].Notes` | body | `string` | no | — |
| `LineItems[].__custom_fields` | body | `object` | no | Map Vista user-defined field names starting with ud to their values. |
| `LineItems[].INCo` | body | `number` | no | — |
| `LineItems[].Loc` | body | `string` | no | Maximum length: 10. |
| `LineItems[].GLCo` | body | `number` | no | — |
| `LineItems[].EMCo` | body | `number` | no | — |
| `LineItems[].Equip` | body | `string` | no | Maximum length: 10. |
| `LineItems[].CostCode` | body | `string` | no | Maximum length: 10. |
| `LineItems[].EMCType` | body | `number` | no | — |
| `LineItems[].CompType` | body | `string` | no | Maximum length: 10. |
| `LineItems[].Component` | body | `string` | no | Maximum length: 10. |
| `LineItems[].WO` | body | `string` | no | Maximum length: 10. |
| `LineItems[].WOItem` | body | `number` | no | — |
| `LineItems[].PO` | body | `string` | no | — |
| `LineItems[].POItem` | body | `number` | no | — |
| `LineItems[].POItemLine` | body | `number` | no | — |
| `LineItems[].SL` | body | `string` | no | — |
| `LineItems[].SLItem` | body | `number` | no | — |
| `LineItems[].SMCo` | body | `number` | no | — |
| `LineItems[].SMWorkOrder` | body | `number` | no | — |
| `LineItems[].Scope` | body | `number` | no | — |
| `LineItems[].SMCostType` | body | `number` | no | — |
| `LineItems[].BatchTransType` | body | `list<string>` | no | Applies to changes on supported line types. Accepted values: `C`. |
