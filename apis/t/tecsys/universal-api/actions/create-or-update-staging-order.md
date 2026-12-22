# Tecsys: Create or Update Staging Order



```
POST https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/create-or-update-staging-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tecsys `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/create-or-update-staging-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dmsStgOrdWebBc": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/create-or-update-staging-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dmsStgOrdWebBc": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dmsStgOrdWebBc` | object | yes |  |
| `dmsStgOrdWebBc.metaStagingRecordStatus` | list<number> | no | Defaults to On Hold (1). Choose Ready for Transfer (2) to allow Tecsys to process the staging order. One of: `1`, `2`, `3`, `4`, `5`, `6`. Default: `1`. |
| `dmsStgOrdWebBc.customer` | string | no | Tecsys customer number. |
| `dmsStgOrdWebBc.customerPo` | string | no | Customer P/O Customer purchase order (PO) number. |
| `dmsStgOrdWebBc.warehouse` | string | no |  |
| `dmsStgOrdWebBc.division` | string | no | Company division code associated with the order. |
| `dmsStgOrdWebBc.externalReference` | string | no | External Reference Free-form reference coming from the external system (MindCloud/Shopify). |
| `dmsStgOrdWebBc.organization` | string | no | Tecsys organization code (multi-company structure). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].openOrderQuantity` | number | no | Open Order Quantity Ordered (open) quantity expressed in the selling unit of measure. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].requestItem` | string | no | Request Item — Item code requested by the customer (Tecsys item number). Key field of the line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].sellingUom` | string | no | Selling UOM Selling unit of measure for the line (e.g. BOX, SQFT, EA). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].warehouse` | string | no |  |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].paymentAmount` | number | no | Payment amount applied to the order. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].warehouse` | string | no |  |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].chargeCode` | string | no | Charge Code Charge type code (e.g. delivery, installation, fuel surcharge). |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].instruction` | string | no | Instruction/note text to print or transmit (up to 1000 characters). |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dmsStgOrdWebBc.metaRecordId` | number | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `dmsStgOrdWebBc.backorderRule` | list<number> | no | Backorder Rule Backorder handling rule applied to the whole order. One of: `1`, `2`, `3`. |
| `dmsStgOrdWebBc.billtoAddress1` | string | no | Bill-To Address 1 Bill-to address line 1. |
| `dmsStgOrdWebBc.billtoAddress2` | string | no | Bill-To Address 2 Bill-to address line 2. |
| `dmsStgOrdWebBc.billtoAddress3` | string | no | Bill-To Address 3 Bill-to address line 3. |
| `dmsStgOrdWebBc.billtoCity` | string | no | Bill-to city. |
| `dmsStgOrdWebBc.billtoCountry` | string | no | Bill-to country code (2 letters). |
| `dmsStgOrdWebBc.billtoName` | string | no | Bill-To Name Name of the customer to be billed. (chargeTo in customer table) |
| `dmsStgOrdWebBc.billtoStateOrProvince` | string | no | Bill-To State or Province Bill-to state / province. |
| `dmsStgOrdWebBc.billtoZipOrPostalCode` | string | no | Bill-To Zip or Postal Code Bill-to postal / zip code. |
| `dmsStgOrdWebBc.cancelBy` | date | no | Cancel By Date Deadline date after which the order can be automatically canceled. |
| `dmsStgOrdWebBc.canceled` | boolean | no | Indicates whether the order is canceled (0 = No, 1 = Yes). |
| `dmsStgOrdWebBc.chargeTo` | string | no | Charge-To Customer Code indicating who freight/charges are billed to (customer, third party, etc.). |
| `dmsStgOrdWebBc.projectNumber` | string | no | Customer project number. |
| `dmsStgOrdWebBc.orderPhone` | string | no | Order Phone phone number of the person who placed this order. |
| `dmsStgOrdWebBc.orderEmail` | string | no | Web order email Email address of the person who placed this order. |
| `dmsStgOrdWebBc.earliestReceiptDate` | date | no | Default Earliest Receipt Date Earliest date the goods can be received. |
| `dmsStgOrdWebBc.estimatedPickDate` | date | no | Default Estimated Pick Date Default estimated picking date for the lines. |
| `dmsStgOrdWebBc.fob` | string | no | Default FOB code (point where shipping responsibility transfers). |
| `dmsStgOrdWebBc.lineType` | list<number> | no | Default line type for the order's lines (regular, SPO, etc.). One of: `1`, `2`, `3`. |
| `dmsStgOrdWebBc.prepaidOrCollect` | list<string> | no | Default Prepaid or Collect Indicates whether freight is prepaid (P) or collect/customer-billed (C), by default. One of: `C`, `H`, `O`, `P`. |
| `dmsStgOrdWebBc.priceDate` | date | no | Default Price Date Default date used to determine the applicable price list. |
| `dmsStgOrdWebBc.priceLevel` | list<number> | no | Default price level/list applied to the order. One of: `1`, `10`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |
| `dmsStgOrdWebBc.requestedReceiptDate` | date | no | Default Requested Receipt Date Default receipt date requested by the customer. |
| `dmsStgOrdWebBc.salesRepresentative` | string | no | Default Sales Representative Default salesperson number. |
| `dmsStgOrdWebBc.shipVia` | string | no | Default Ship Via Default carrier / shipping method. |
| `dmsStgOrdWebBc.stockReservationType` | list<number> | no | Default stock reservation type for the lines. One of: `0`, `1`, `2`. |
| `dmsStgOrdWebBc.vatRegion` | string | no | Default VAT region, for international orders. |
| `dmsStgOrdWebBc.vatStatus` | list<string> | no | Default VAT status (taxable/exempt). One of: `1`, `2`, `3`, `4`. |
| `dmsStgOrdWebBc.externalSystemName` | string | no | Inbound External System Name Name of the external system that originated the order (e.g. MINDCLOUD). |
| `dmsStgOrdWebBc.order` | number | no | Tecsys order number. Leave empty on create (system-generated) or supply it if using external numbering. |
| `dmsStgOrdWebBc.orderDate` | date | no | Order Date Order creation date. |
| `dmsStgOrdWebBc.orderDiscountPercent` | number | no | Order Discount Percent Discount percentage applied globally to the order. |
| `dmsStgOrdWebBc.orderEntryScope` | list<number> | no | Order entry scope (e.g. full, partial). One of: `1`, `2`, `3`, `4`, `5`, `6`. |
| `dmsStgOrdWebBc.orderType` | string | no | Order type (e.g. regular order, sample, return). |
| `dmsStgOrdWebBc.orderedBy` | string | no | Ordered By Name of the person or system that placed the order (Prosol custom field). |
| `dmsStgOrdWebBc.poDate` | date | no | P/O Date Customer purchase order (PO) date. |
| `dmsStgOrdWebBc.paymentMethod` | list<number> | no | Order payment method (e.g. card, account, cash). One of: `1`, `2`, `3`, `4`. |
| `dmsStgOrdWebBc.priority` | number | no | Shipping Priority Order processing priority code. |
| `dmsStgOrdWebBc.scheduleGroupCode` | string | no | Schedule Group Scheduling/delivery group code used to group orders together. |
| `dmsStgOrdWebBc.shipComplete` | boolean | no | Indicates whether the order must ship complete only (0/1). |
| `dmsStgOrdWebBc.shiptoAddress1` | string | no | Ship-To Address 1 Ship-to address line 1. |
| `dmsStgOrdWebBc.shiptoAddress2` | string | no | Ship-To Address 2 Ship-to address line 2. |
| `dmsStgOrdWebBc.shiptoCity` | string | no | Ship-to city. |
| `dmsStgOrdWebBc.shiptoCountry` | string | no | Ship-to country code. |
| `dmsStgOrdWebBc.shiptoName` | string | no | Ship-To Name Name of the ship-to recipient. |
| `dmsStgOrdWebBc.shiptoStateOrProvince` | string | no | Ship-To State or Provinc Ship-to state / province. |
| `dmsStgOrdWebBc.shiptoZipOrPostalCode` | string | no | Ship-To Zip or Postal Code Ship-to postal / zip code. |
| `dmsStgOrdWebBc.isSubjectToMinimumShipment` | boolean | no | Subject to Minimum Shipment Indicates whether the order is subject to a minimum shipment quantity (0/1). |
| `dmsStgOrdWebBc.commentText` | string | no | Long free-form comment/note (long text) on the order. |
| `dmsStgOrdWebBc.term` | string | no | Payment terms code granted to the customer. |
| `dmsStgOrdWebBc.assignedUser` | string | no | Assigned User User to whom the order is assigned (mapped from data.AssignedUser). |
| `dmsStgOrdWebBc.shipToPhone` | string | no | Ship-To Phone Phone number of the shipping address contact (mapped from ShippingAddress.ShipToPhone). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc` | object | no |  |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[]` | array<object> | no |  |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].metaRecordId` | number | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].metaStagingChildRecordStatus` | list<number> | no | One of: `1`, `2`. Default: `1`. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].assetItemQuantityAdjusted` | number | no | Asset Item Quantity Adjusted Adjustment quantity for an asset-type item. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].assetItemQuantityReturned` | number | no | Asset Item Quantity Returned Returned quantity for an asset-type item. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].assetTransactionType` | list<number> | no | Asset Transaction Type Transaction type for an asset-type item. One of: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].descriptionLine1` | string | no | Description Line 1 Extended item description line 1 (free text printed on documents). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].descriptionLine2` | string | no | Description Line 2 Extended item description line 2. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].descriptionLine3` | string | no | Description Line 3 Extended item descriptio line 3. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].descriptionLine4` | string | no | Description Line 4 Extended item description line 4. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].orderId` | number | no | Order ID Internal identifier of the parent order (technical link to the header). Leave empty on create. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].customChar3` | string | no |  |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].webPromoDisc` | number | no | Web Promo Discount Web promotional discount applied to the line (Prosol custom field). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].overrideGrossPrice` | number | no | Overridden Gross Price Forced replacement gross price on the line (overrides the calculated price). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].earliestReceiptDate` | date | no | Earliest Receipt Date Earliest date this line can be received. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].fob` | string | no | FOB code specific to this line (otherwise inherited from the header). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].grossWeight` | number | no | Gross weight of the line. Default: `0`. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].itemDescription` | string | no | Short item description (usually taken from the item master). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].lineNumber` | number | no | Sequential line number in the order. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].lineType` | list<number> | no | Line type (regular, SPO - special purchase order, etc.). One of: `1`, `2`, `3`. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].pickDate` | date | no | Pick Date Estimated picking date for this line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].prepaidOrCollect` | list<string> | no | Prepaid or Collect Prepaid/collect freight mode specific to the line. One of: `C`, `H`, `O`, `P`. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].priceDate` | date | no | Price Date — Date used to calculate this line's price. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].priceLevel` | list<number> | no | Price level specific to the line (otherwise inherited from the header). One of: `1`, `10`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].requestedDate` | date | no | Requested Date Receipt date requested by the customer for this line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].salesRepresentative` | string | no | Sales Representative Salesperson associated with this line (otherwise inherited from the header). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shipVia` | string | no | Ship Vi Carrier specific to this line (otherwise inherited from the header). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shiptoAddress1` | string | no | Ship-To Address 1 Ship-to address specific to the line line 1 (partial shipment to another address). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shiptoAddress2` | string | no | Ship-To Address 2 Ship-to address specific to the line line 2. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shiptoCity` | string | no | Ship-to city specific to the line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shiptoCountry` | string | no | Ship-to country specific to the line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shiptoName` | string | no | Ship-To Name Recipient name specific to the line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shiptoStateOrProvince` | string | no | Ship-To State or Province Ship-to state/province specific to the line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].shiptoZipOrPostalCode` | string | no | Ship-To Zip or Postal Code Ship-to postal code specific to the line. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].uomGroup` | string | no | UOM Group Unit-of-measure group applicable to the line's item. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].vendor` | string | no | Vendor number associated with the item (useful for direct purchase/SPO). |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].vendorItem` | string | no | Vendor Item Item number as defined by the vendor. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].volume` | number | no | Volume of the line (used for freight/load calculations). Default: `0`. |
| `dmsStgOrdWebBc.dmsStgOrdLWebBc.line[].affectDemand` | list<string> | no | Affect Demand Indicates whether the line affects demand/forecast planning; derived from whether the item is a special order (SpecialOrder flag). One of: `N`, `Y`. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc` | object | no |  |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[]` | array<object> | no |  |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].metaRecordId` | number | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].metaStagingChildRecordStatus` | list<number> | no | One of: `1`, `2`. Default: `1`. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].cashDrawer` | string | no | Cash drawer code used for this payment (point-of-sale context). |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].creditCardType` | string | no | Credit card type used (e.g. VISA, MC, AMEX). |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].paymentType` | list<number> | no | Payment type/method (e.g. card, cash, customer account). One of: `1`, `2`, `3`. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].customChar1` | string | no | Credit Card Checksum Free custom field #1 related to the payment. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].customChar2` | string | no | Moneris Authorization Number Free custom field #2 related to the payment. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].allowManualCCProcess` | string | no | Manual credit-card processing flag. The Word guide specifies Y for this integration. |
| `dmsStgOrdWebBc.dmsStgOrdPWebBc.line[].customChar4` | string | no |  |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc` | object | no |  |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[]` | array<object> | no |  |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].metaRecordId` | number | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].metaStagingChildRecordStatus` | list<number> | no | One of: `1`, `2`. Default: `1`. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].chargeAmountType` | list<string> | no | Charge amount type: fixed amount ($) or percentage (%). One of: `$`, `%`. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].chargeAmountOrPercent` | number | no | Charge Amount or Percent Charge value: dollar amount or percentage, depending on ChargeAmountType. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].chargeApplication` | list<number> | no | Charge Application Indicates whether the charge applies to the order, the line, etc. One of: `0`, `1`, `2`. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].chargeCost` | number | no | Charge Cost Internal (non-billed) cost associated with this charge. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].costApplication` | list<number> | no | Cost Application Indicates how the charge's cost is applied/allocated. One of: `0`, `1`, `2`. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].gstCode` | string | no | GST Code GST tax group code applicable to the charge. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].pstCode` | string | no | PST Code PST/QST tax group code applicable to the charge. |
| `dmsStgOrdWebBc.dmsStgOrdChrgWebBc.line[].taxable` | list<string> | no | Indicates whether this charge is taxable (0 = No, 1 = Yes). One of: `0`, `1`, `2`. |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc` | object | no |  |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[]` | array<object> | no |  |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].metaRecordId` | number | no | Leave empty when creating a new staging record. Supply an existing staging record ID only when updating it. |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].metaStagingChildRecordStatus` | list<number> | no | One of: `1`, `2`. Default: `1`. |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].customForm` | boolean | no | Applies this instruction to the custom form (0/1). |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].instructionPrintControl` | list<number> | no | Instruction Print Control Controls where/when the instruction is printed (order, line, etc.). One of: `0`, `1`, `2`. |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].invoice` | boolean | no | Applies this instruction to the invoice (0/1). |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].orderConfirmation` | boolean | no | Applies this instruction to the order confirmation (0/1). |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].orderId` | number | no | Order ID Internal identifier of the parent order (technical link). Leave empty on create. |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].pps` | boolean | no | Applies this instruction to the PPS (Pick/Pack/Ship warehouse documents) (0/1). |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].printSequence` | number | no | Print Sequence Print order of the instruction when several are present. |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].purchaseOrder` | boolean | no | Applies this instruction to the purchase order (0/1). |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].shippingLabel` | boolean | no | Applies this instruction to the shipping label (0/1). |
| `dmsStgOrdWebBc.dmsStgOrdInstWebBc.line[].instructionSequence` | number | no | Instruction Sequence Sequential number identifying the instruction line's position (separate technical field from PrintSequence). |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Tecsys API returns.

## Native endpoint

Through the native Tecsys API, this operation is `POST /itopia/ws/DmsWebService` (base URL `https://prosol-test.npr.app.tecsys.cloud:443`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-staging-order.md) for the provider-specific parameters and requirements.

