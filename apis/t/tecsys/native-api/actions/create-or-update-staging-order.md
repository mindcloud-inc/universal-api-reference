# Create or Update Staging Order with Tecsys

## Endpoint

- **Method:** `POST`
- **Path:** `/itopia/ws/DmsWebService`
- **Base URL:** `https://prosol-test.npr.app.tecsys.cloud:443`

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `DmsStgOrdWebBc` | body | `object` | yes | — |
| `DmsStgOrdWebBc.MetaRecordId` | body | `number` | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `DmsStgOrdWebBc.MetaStagingRecordStatus` | body | `list<number>` | no | Defaults to On Hold (1). Choose Ready for Transfer (2) to allow Tecsys to process the staging order. Accepted values: `1`, `2`, `3`, `4`, `5`, `6`. |
| `DmsStgOrdWebBc.BackorderRule` | body | `list<number>` | no | Backorder Rule Backorder handling rule applied to the whole order. Accepted values: `1`, `2`, `3`. |
| `DmsStgOrdWebBc.BilltoAddress1` | body | `string` | no | Bill-To Address 1 Bill-to address line 1. Maximum length: 512. |
| `DmsStgOrdWebBc.BilltoAddress2` | body | `string` | no | Bill-To Address 2 Bill-to address line 2. Maximum length: 512. |
| `DmsStgOrdWebBc.BilltoAddress3` | body | `string` | no | Bill-To Address 3 Bill-to address line 3. Maximum length: 512. |
| `DmsStgOrdWebBc.BilltoCity` | body | `string` | no | Bill-to city. Maximum length: 512. |
| `DmsStgOrdWebBc.BilltoCountry` | body | `string` | no | Bill-to country code (2 letters). Maximum length: 512. |
| `DmsStgOrdWebBc.BilltoName` | body | `string` | no | Bill-To Name Name of the customer to be billed. (chargeTo in customer table) Maximum length: 512. |
| `DmsStgOrdWebBc.BilltoStateOrProvince` | body | `string` | no | Bill-To State or Province Bill-to state / province. Maximum length: 512. |
| `DmsStgOrdWebBc.BilltoZipOrPostalCode` | body | `string` | no | Bill-To Zip or Postal Code Bill-to postal / zip code. Maximum length: 512. |
| `DmsStgOrdWebBc.CancelBy` | body | `date` | no | Cancel By Date Deadline date after which the order can be automatically canceled. |
| `DmsStgOrdWebBc.Canceled` | body | `boolean` | no | Indicates whether the order is canceled (0 = No, 1 = Yes). |
| `DmsStgOrdWebBc.ChargeTo` | body | `string` | no | Charge-To Customer Code indicating who freight/charges are billed to (customer, third party, etc.). Maximum length: 512. |
| `DmsStgOrdWebBc.Customer` | body | `string` | no | Tecsys customer number. Maximum length: 512. |
| `DmsStgOrdWebBc.ProjectNumber` | body | `string` | no | Customer project number. Maximum length: 30. |
| `DmsStgOrdWebBc.OrderPhone` | body | `string` | no | Order Phone  phone number of the person who placed this order. Maximum length: 255. |
| `DmsStgOrdWebBc.OrderEmail` | body | `string` | no | Web order email Email address of the person who placed this order. Maximum length: 255. |
| `DmsStgOrdWebBc.CustomerPo` | body | `string` | no | Customer P/O Customer purchase order (PO) number. Maximum length: 512. |
| `DmsStgOrdWebBc.EarliestReceiptDate` | body | `date` | no | Default Earliest Receipt Date Earliest date the goods can be received. |
| `DmsStgOrdWebBc.EstimatedPickDate` | body | `date` | no | Default Estimated Pick Date Default estimated picking date for the lines. |
| `DmsStgOrdWebBc.Fob` | body | `string` | no | Default FOB code (point where shipping responsibility transfers). Maximum length: 512. |
| `DmsStgOrdWebBc.LineType` | body | `list<number>` | no | Default line type for the order's lines (regular, SPO, etc.). Accepted values: `1`, `2`, `3`. |
| `DmsStgOrdWebBc.PrepaidOrCollect` | body | `list<string>` | no | Default Prepaid or Collect Indicates whether freight is prepaid (P) or collect/customer-billed (C), by default. Accepted values: `C`, `H`, `O`, `P`. Maximum length: 1. |
| `DmsStgOrdWebBc.PriceDate` | body | `date` | no | Default Price Date Default date used to determine the applicable price list. |
| `DmsStgOrdWebBc.PriceLevel` | body | `list<number>` | no | Default price level/list applied to the order. Accepted values: `1`, `10`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |
| `DmsStgOrdWebBc.RequestedReceiptDate` | body | `date` | no | Default Requested Receipt Date Default receipt date requested by the customer. |
| `DmsStgOrdWebBc.SalesRepresentative` | body | `string` | no | Default Sales Representative Default salesperson number. Maximum length: 512. |
| `DmsStgOrdWebBc.ShipVia` | body | `string` | no | Default Ship Via Default carrier / shipping method. Maximum length: 512. |
| `DmsStgOrdWebBc.StockReservationType` | body | `list<number>` | no | Default stock reservation type for the lines. Accepted values: `0`, `1`, `2`. |
| `DmsStgOrdWebBc.VatRegion` | body | `string` | no | Default VAT region, for international orders. Maximum length: 512. |
| `DmsStgOrdWebBc.VatStatus` | body | `list<string>` | no | Default VAT status (taxable/exempt). Accepted values: `1`, `2`, `3`, `4`. Maximum length: 1. |
| `DmsStgOrdWebBc.Warehouse` | body | `string` | no | Maximum length: 512. |
| `DmsStgOrdWebBc.Division` | body | `string` | no | Company division code associated with the order. Maximum length: 512. |
| `DmsStgOrdWebBc.ExternalReference` | body | `string` | no | External Reference Free-form reference coming from the external system (MindCloud/Shopify). Maximum length: 512. |
| `DmsStgOrdWebBc.ExternalSystemName` | body | `string` | no | Inbound External System Name Name of the external system that originated the order (e.g. MINDCLOUD). Maximum length: 512. |
| `DmsStgOrdWebBc.Order` | body | `number` | no | Tecsys order number. Leave empty on create (system-generated) or supply it if using external numbering. |
| `DmsStgOrdWebBc.OrderDate` | body | `date` | no | Order Date Order creation date. |
| `DmsStgOrdWebBc.OrderDiscountPercent` | body | `number` | no | Order Discount Percent Discount percentage applied globally to the order. |
| `DmsStgOrdWebBc.OrderEntryScope` | body | `list<number>` | no | Order entry scope (e.g. full, partial). Accepted values: `1`, `2`, `3`, `4`, `5`, `6`. |
| `DmsStgOrdWebBc.OrderType` | body | `string` | no | Order type (e.g. regular order, sample, return). Maximum length: 512. |
| `DmsStgOrdWebBc.OrderedBy` | body | `string` | no | Ordered By Name of the person or system that placed the order (Prosol custom field). Maximum length: 40. |
| `DmsStgOrdWebBc.Organization` | body | `string` | no | Tecsys organization code (multi-company structure). Maximum length: 512. |
| `DmsStgOrdWebBc.PoDate` | body | `date` | no | P/O Date Customer purchase order (PO) date. |
| `DmsStgOrdWebBc.PaymentMethod` | body | `list<number>` | no | Order payment method (e.g. card, account, cash). Accepted values: `1`, `2`, `3`, `4`. |
| `DmsStgOrdWebBc.Priority` | body | `number` | no | Shipping Priority Order processing priority code. |
| `DmsStgOrdWebBc.ScheduleGroupCode` | body | `string` | no | Schedule Group Scheduling/delivery group code used to group orders together. Maximum length: 512. |
| `DmsStgOrdWebBc.ShipComplete` | body | `boolean` | no | Indicates whether the order must ship complete only (0/1). |
| `DmsStgOrdWebBc.ShiptoAddress1` | body | `string` | no | Ship-To Address 1 Ship-to address line 1. Maximum length: 512. |
| `DmsStgOrdWebBc.ShiptoAddress2` | body | `string` | no | Ship-To Address 2 Ship-to address line 2. Maximum length: 512. |
| `DmsStgOrdWebBc.ShiptoCity` | body | `string` | no | Ship-to city. Maximum length: 512. |
| `DmsStgOrdWebBc.ShiptoCountry` | body | `string` | no | Ship-to country code. Maximum length: 512. |
| `DmsStgOrdWebBc.ShiptoName` | body | `string` | no | Ship-To Name Name of the ship-to recipient. Maximum length: 512. |
| `DmsStgOrdWebBc.ShiptoStateOrProvince` | body | `string` | no | Ship-To State or Provinc Ship-to state / province. Maximum length: 512. |
| `DmsStgOrdWebBc.ShiptoZipOrPostalCode` | body | `string` | no | Ship-To Zip or Postal Code Ship-to postal / zip code. Maximum length: 512. |
| `DmsStgOrdWebBc.IsSubjectToMinimumShipment` | body | `boolean` | no | Subject to Minimum Shipment Indicates whether the order is subject to a minimum shipment quantity (0/1). |
| `DmsStgOrdWebBc.CommentText` | body | `string` | no | Long free-form comment/note (long text) on the order. Maximum length: 100000. |
| `DmsStgOrdWebBc.Term` | body | `string` | no | Payment terms code granted to the customer. Maximum length: 512. |
| `DmsStgOrdWebBc.AssignedUser` | body | `string` | no | Assigned User User to whom the order is assigned (mapped from data.AssignedUser). Maximum length: 255. |
| `DmsStgOrdWebBc.ShipToPhone` | body | `string` | no | Ship-To Phone Phone number of the shipping address contact (mapped from ShippingAddress.ShipToPhone). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc` | body | `object` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[]` | body | `array<object>` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].MetaRecordId` | body | `number` | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].MetaStagingChildRecordStatus` | body | `list<number>` | no | Accepted values: `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].AssetItemQuantityAdjusted` | body | `number` | no | Asset Item Quantity Adjusted Adjustment quantity for an asset-type item. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].AssetItemQuantityReturned` | body | `number` | no | Asset Item Quantity Returned Returned quantity for an asset-type item. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].AssetTransactionType` | body | `list<number>` | no | Asset Transaction Type Transaction type for an asset-type item. Accepted values: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].DescriptionLine1` | body | `string` | no | Description Line 1 Extended item description line 1 (free text printed on documents). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].DescriptionLine2` | body | `string` | no | Description Line 2 Extended item description line 2. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].DescriptionLine3` | body | `string` | no | Description Line 3 Extended item descriptio line 3. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].DescriptionLine4` | body | `string` | no | Description Line 4 Extended item description line 4. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].OrderId` | body | `number` | no | Order ID Internal identifier of the parent order (technical link to the header). Leave empty on create. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].CustomChar3` | body | `string` | no | Maximum length: 255. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].WebPromoDisc` | body | `number` | no | Web Promo Discount Web promotional discount applied to the line (Prosol custom field). |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].OverrideGrossPrice` | body | `number` | no | Overridden Gross Price Forced replacement gross price on the line (overrides the calculated price). |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].EarliestReceiptDate` | body | `date` | no | Earliest Receipt Date Earliest date this line can be received. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].Fob` | body | `string` | no | FOB code specific to this line (otherwise inherited from the header). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].GrossWeight` | body | `number` | no | Gross weight of the line. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ItemDescription` | body | `string` | no | Short item description (usually taken from the item master). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].LineNumber` | body | `number` | no | Sequential line number in the order. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].LineType` | body | `list<number>` | no | Line type (regular, SPO - special purchase order, etc.). Accepted values: `1`, `2`, `3`. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].OpenOrderQuantity` | body | `number` | no | Open Order Quantity Ordered (open) quantity expressed in the selling unit of measure. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].PickDate` | body | `date` | no | Pick Date Estimated picking date for this line. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].PrepaidOrCollect` | body | `list<string>` | no | Prepaid or Collect Prepaid/collect freight mode specific to the line. Accepted values: `C`, `H`, `O`, `P`. Maximum length: 1. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].PriceDate` | body | `date` | no | Price Date — Date used to calculate this line's price. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].PriceLevel` | body | `list<number>` | no | Price level specific to the line (otherwise inherited from the header). Accepted values: `1`, `10`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].RequestItem` | body | `string` | no | Request Item — Item code requested by the customer (Tecsys item number). Key field of the line. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].RequestedDate` | body | `date` | no | Requested Date Receipt date requested by the customer for this line. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].SalesRepresentative` | body | `string` | no | Sales Representative Salesperson associated with this line (otherwise inherited from the header). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].SellingUom` | body | `string` | no | Selling UOM Selling unit of measure for the line (e.g. BOX, SQFT, EA). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShipVia` | body | `string` | no | Ship Vi Carrier specific to this line (otherwise inherited from the header). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShiptoAddress1` | body | `string` | no | Ship-To Address 1 Ship-to address specific to the line line 1 (partial shipment to another address). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShiptoAddress2` | body | `string` | no | Ship-To Address 2 Ship-to address specific to the line line 2. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShiptoCity` | body | `string` | no | Ship-to city specific to the line. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShiptoCountry` | body | `string` | no | Ship-to country specific to the line. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShiptoName` | body | `string` | no | Ship-To Name Recipient name specific to the line. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShiptoStateOrProvince` | body | `string` | no | Ship-To State or Province Ship-to state/province specific to the line. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].ShiptoZipOrPostalCode` | body | `string` | no | Ship-To Zip or Postal Code Ship-to postal code specific to the line. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].UomGroup` | body | `string` | no | UOM Group Unit-of-measure group applicable to the line's item. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].Vendor` | body | `string` | no | Vendor number associated with the item (useful for direct purchase/SPO). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].VendorItem` | body | `string` | no | Vendor Item Item number as defined by the vendor. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].Volume` | body | `number` | no | Volume of the line (used for freight/load calculations). |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].Warehouse` | body | `string` | no | Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdLWebBc.Line[].AffectDemand` | body | `list<string>` | no | Affect Demand Indicates whether the line affects demand/forecast planning; derived from whether the item is a special order (SpecialOrder flag). Accepted values: `N`, `Y`. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc` | body | `object` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[]` | body | `array<object>` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].MetaRecordId` | body | `number` | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].MetaStagingChildRecordStatus` | body | `list<number>` | no | Accepted values: `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].CashDrawer` | body | `string` | no | Cash drawer code used for this payment (point-of-sale context). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].CreditCardType` | body | `string` | no | Credit card type used (e.g. VISA, MC, AMEX). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].PaymentAmount` | body | `number` | no | Payment amount applied to the order. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].PaymentType` | body | `list<number>` | no | Payment type/method (e.g. card, cash, customer account). Accepted values: `1`, `2`, `3`. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].CustomChar1` | body | `string` | no | Credit Card Checksum Free custom field #1 related to the payment. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].CustomChar2` | body | `string` | no | Moneris Authorization Number Free custom field #2 related to the payment. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].AllowManualCCProcess` | body | `string` | no | Manual credit-card processing flag. The Word guide specifies Y for this integration. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].CustomChar4` | body | `string` | no | Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdPWebBc.Line[].Warehouse` | body | `string` | no | Maximum length: 12. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc` | body | `object` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[]` | body | `array<object>` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].MetaRecordId` | body | `number` | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].MetaStagingChildRecordStatus` | body | `list<number>` | no | Accepted values: `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].ChargeAmountType` | body | `list<string>` | no | Charge amount type: fixed amount ($) or percentage (%). Accepted values: `$`, `%`. Maximum length: 1. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].ChargeAmountOrPercent` | body | `number` | no | Charge Amount or Percent Charge value: dollar amount or percentage, depending on ChargeAmountType. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].ChargeApplication` | body | `list<number>` | no | Charge Application Indicates whether the charge applies to the order, the line, etc. Accepted values: `0`, `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].ChargeCode` | body | `string` | no | Charge Code Charge type code (e.g. delivery, installation, fuel surcharge). Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].ChargeCost` | body | `number` | no | Charge Cost Internal (non-billed) cost associated with this charge. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].CostApplication` | body | `list<number>` | no | Cost Application Indicates how the charge's cost is applied/allocated. Accepted values: `0`, `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].GstCode` | body | `string` | no | GST Code GST tax group code applicable to the charge. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].PstCode` | body | `string` | no | PST Code PST/QST tax group code applicable to the charge. Maximum length: 512. |
| `DmsStgOrdWebBc.DmsStgOrdChrgWebBc.Line[].Taxable` | body | `list<string>` | no | Indicates whether this charge is taxable (0 = No, 1 = Yes). Accepted values: `0`, `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc` | body | `object` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[]` | body | `array<object>` | no | — |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].MetaRecordId` | body | `number` | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].MetaStagingChildRecordStatus` | body | `list<number>` | no | Accepted values: `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].CustomForm` | body | `boolean` | no | Applies this instruction to the custom form (0/1). |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].Instruction` | body | `string` | no | Instruction/note text to print or transmit (up to 1000 characters). Maximum length: 1000. |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].InstructionPrintControl` | body | `list<number>` | no | Instruction Print Control Controls where/when the instruction is printed (order, line, etc.). Accepted values: `0`, `1`, `2`. |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].Invoice` | body | `boolean` | no | Applies this instruction to the invoice (0/1). |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].OrderConfirmation` | body | `boolean` | no | Applies this instruction to the order confirmation (0/1). |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].OrderId` | body | `number` | no | Order ID Internal identifier of the parent order (technical link). Leave empty on create. |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].Pps` | body | `boolean` | no | Applies this instruction to the PPS (Pick/Pack/Ship warehouse documents) (0/1). |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].PrintSequence` | body | `number` | no | Print Sequence Print order of the instruction when several are present. |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].PurchaseOrder` | body | `boolean` | no | Applies this instruction to the purchase order (0/1). |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].ShippingLabel` | body | `boolean` | no | Applies this instruction to the shipping label (0/1). |
| `DmsStgOrdWebBc.DmsStgOrdInstWebBc.Line[].InstructionSequence` | body | `number` | no | Instruction Sequence Sequential number identifying the instruction line's position (separate technical field from PrintSequence). |
