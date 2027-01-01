# Ramp: Create Purchase Order



```
POST https://connect.mindcloud.co/v2/universal/apps/ramp/actions/create-purchase-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ramp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/create-purchase-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityId": "string",
    "currency": "AED",
    "threeWayMatchEnabled": true,
    "lineItems[]": [
      {}
    ],
    "lineItems[].unitPrice": "string",
    "lineItems[].unitQuantity": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/create-purchase-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityId": "string",
      "currency": "AED",
      "threeWayMatchEnabled": true,
      "lineItems[]": [{}],
      "lineItems[].unitPrice": "string",
      "lineItems[].unitQuantity": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityId` | string | yes | Ramp business entity UUID for this order. |
| `currency` | list<string> | yes | Choose the currency code for all lines on this order. One of: `AED`, `AFN`, `ALL`, `AMD`, `ANG`, `AOA`, `ARS`, `AUD`, `AWG`, `AZN`, `BAM`, `BBD`, `BDT`, `BGN`, `BHD`, `BIF`, `BMD`, `BND`, `BOB`, `BOV`, `BRL`, `BSD`, `BTN`, `BWP`, `BYN`, `BZD`, `CAD`, `CDF`, `CHE`, `CHF`, `CHW`, `CLF`, `CLP`, `CNH`, `CNY`, `COP`, `COU`, `CRC`, `CUC`, `CUP`, `CVE`, `CZK`, `DJF`, `DKK`, `DOP`, `DZD`, `EGP`, `ERN`, `ETB`, `EUR`, `EURC`, `FJD`, `FKP`, `GBP`, `GEL`, `GHS`, `GIP`, `GMD`, `GNF`, `GTQ`, `GYD`, `HKD`, `HNL`, `HRK`, `HTG`, `HUF`, `IDR`, `ILS`, `INR`, `IQD`, `IRR`, `ISK`, `JMD`, `JOD`, `JPY`, `KES`, `KGS`, `KHR`, `KMF`, `KPW`, `KRW`, `KWD`, `KYD`, `KZT`, `LAK`, `LBP`, `LKR`, `LRD`, `LSL`, `LYD`, `MAD`, `MDL`, `MGA`, `MKD`, `MMK`, `MNT`, `MOP`, `MRU`, `MUR`, `MVR`, `MWK`, `MXN`, `MXNB`, `MXV`, `MYR`, `MZN`, `NAD`, `NGN`, `NIO`, `NOK`, `NPR`, `NZD`, `OMR`, `OPEN_USD`, `PAB`, `PEN`, `PGK`, `PHP`, `PKR`, `PLN`, `PYG`, `QAR`, `RON`, `RSD`, `RUB`, `RWF`, `SAR`, `SBD`, `SCR`, `SDG`, `SEK`, `SGD`, `SHP`, `SLE`, `SLL`, `SOS`, `SRD`, `SSP`, `STN`, `SVC`, `SYP`, `SZL`, `THB`, `TJS`, `TMT`, `TND`, `TOP`, `TRY`, `TTD`, `TWD`, `TZS`, `UAH`, `UGX`, `USD`, `USDB`, `USDC`, `USDG`, `USDT`, `USN`, `UYI`, `UYU`, `UYW`, `UZS`, `VED`, `VES`, `VND`, `VUV`, `WST`, `XAD`, `XAF`, `XAG`, `XAU`, `XBA`, `XBB`, `XBC`, `XBD`, `XCD`, `XCG`, `XDR`, `XOF`, `XPD`, `XPF`, `XPT`, `XSU`, `XTS`, `XUA`, `XXX`, `YER`, `ZAR`, `ZMW`, `ZWG`, `ZWL`. |
| `threeWayMatchEnabled` | boolean | yes | Set true to use item receipts for three-way matching, or false to disable it. |
| `lineItems[]` | array<object> | yes | Enter each line with its unit price and quantity. |
| `lineItems[].unitPrice` | string | yes | Enter the price per unit as a decimal string. |
| `lineItems[].unitQuantity` | string | yes | Enter the quantity as a decimal string. Fractional quantities are supported. |
| `lineItems[].description` | string | no | Describe the goods or services on this line. |
| `lineItems[].externalId` | string | no | Your identifier for this line. It must be unique within the order and cannot be changed later. |
| `lineItems[].startDate` | string | no | First spending date for this line in YYYY-MM-DD format. |
| `lineItems[].endDate` | string | no | Last spending date for this line in YYYY-MM-DD format. |
| `lineItems[].withholdingRate` | string | no | Overrides the order rate for this line. Enter a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `lineItems[].accountingFieldSelections[]` | array<object> | no | Code this line with accounting selections. Each selection needs a field external ID and either an option external ID or free form text. |
| `lineItems[].accountingFieldSelections[].fieldExternalId` | string | no | Required for each selection. Enter the accounting field ID from the external system. |
| `lineItems[].accountingFieldSelections[].fieldOptionExternalId` | string | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `lineItems[].accountingFieldSelections[].freeFormText` | string | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |
| `vendorId` | string | no | Ramp vendor UUID. |
| `ownerId` | string | no | Ramp owner UUID. If omitted, Ramp uses the API caller. |
| `externalId` | string | no | Your identifier for this order. It must be unique within the business and cannot be changed later. |
| `purchaseOrderNumber` | string | no | Use a unique PREFIX-number. The prefix allows uppercase letters, digits and dashes. Omit to use automatic numbering if a prefix is configured in Ramp. |
| `name` | string | no | Enter an order name with at least one non-space character. |
| `memo` | string | no | Additional information about the order. |
| `netPaymentTerms` | number | no | Enter the whole number of days from invoice receipt until payment is due. |
| `promiseDate` | string | no | Expected delivery date in YYYY-MM-DD format. |
| `spendStartDate` | string | no | First spending date for the order in YYYY-MM-DD format. |
| `spendEndDate` | string | no | Last spending date for the order in YYYY-MM-DD format. |
| `withholdingDefaultRate` | string | no | Enter the default retainage as a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `accountingFieldSelections[]` | array<object> | no | Ramp generally supports one vendor accounting field on the order. Each selection needs a field external ID and either an option external ID or free form text. |
| `accountingFieldSelections[].fieldExternalId` | string | no | Required for each selection. Enter the accounting field ID from the external system. |
| `accountingFieldSelections[].fieldOptionExternalId` | string | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `accountingFieldSelections[].freeFormText` | string | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ramp API returns.

## Native endpoint

Through the native Ramp API, this operation is `POST purchase-orders` (base URL `https://{{credentials.environment}}/developer/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-purchase-order.md) for the provider-specific parameters and requirements.

