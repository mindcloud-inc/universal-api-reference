# aamarPay: Search Transaction

Retrieves transaction details from aamarPay by merchant transaction ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/aamarPay/actions/search-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a aamarPay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aamarPay/actions/search-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "1231231773"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aamarPay/actions/search-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "1231231773"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Merchant transaction id or request id to search. Example: `1231231773`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "amountBdt": "string",
      "amountCurrency": "string",
      "amountOriginal": "string",
      "approvalCode": "string",
      "bankTrxid": "string",
      "binCardcategory": "string",
      "binCardtype": "string",
      "binCountry": "string",
      "binIssuer": "string",
      "callType": "string",
      "cardnumber": "string",
      "checkoutStatus": "string",
      "convertionRate": "string",
      "currency": "string",
      "currencyMerchant": "string",
      "cusAdd1": "string",
      "cusAdd2": "string",
      "cusCity": "string",
      "cusCountry": "string",
      "cusEmail": "ava@example.com",
      "cusFax": {},
      "cusName": "Ava Chen",
      "cusPhone": "string",
      "cusPostcode": {},
      "cusState": {},
      "date": "2026-05-07T12:00:00.000Z",
      "dateProcessed": "2026-05-07T12:00:00.000Z",
      "desc": "string",
      "docRecived": "string",
      "emailSend": "ava@example.com",
      "errorCode": "string",
      "errorTitle": "string",
      "ip": "string",
      "merchantId": "string",
      "merTxnid": "string",
      "optA": "string",
      "optB": "string",
      "optC": "string",
      "optD": "string",
      "paymentProcessor": "string",
      "paymentType": "string",
      "payStatus": "string",
      "pgTxnid": "string",
      "processingCharge": "string",
      "processingRatio": "string",
      "recAmount": "string",
      "riskLevel": "string",
      "riskTitle": "string",
      "shipAdd1": {},
      "shipAdd2": {},
      "shipCity": {},
      "shipCountry": {},
      "shipName": {},
      "shipPostcode": {},
      "shipState": {},
      "statusCode": "string",
      "statusTitle": "string",
      "storeAmount": "string",
      "storeId": "string",
      "verifyStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `amountBdt` | string |  |
| `amountCurrency` | string |  |
| `amountOriginal` | string |  |
| `approvalCode` | string |  |
| `bankTrxid` | string |  |
| `binCardcategory` | string |  |
| `binCardtype` | string |  |
| `binCountry` | string |  |
| `binIssuer` | string |  |
| `callType` | string |  |
| `cardnumber` | string |  |
| `checkoutStatus` | string |  |
| `convertionRate` | string |  |
| `currency` | string |  |
| `currencyMerchant` | string |  |
| `cusAdd1` | string |  |
| `cusAdd2` | string |  |
| `cusCity` | string |  |
| `cusCountry` | string |  |
| `cusEmail` | string |  |
| `cusFax` | object |  |
| `cusName` | string |  |
| `cusPhone` | string |  |
| `cusPostcode` | object |  |
| `cusState` | object |  |
| `date` | date |  |
| `dateProcessed` | date |  |
| `desc` | string |  |
| `docRecived` | string |  |
| `emailSend` | string |  |
| `errorCode` | string |  |
| `errorTitle` | string |  |
| `ip` | string |  |
| `merchantId` | string |  |
| `merTxnid` | string |  |
| `optA` | string |  |
| `optB` | string |  |
| `optC` | string |  |
| `optD` | string |  |
| `paymentProcessor` | string |  |
| `paymentType` | string |  |
| `payStatus` | string |  |
| `pgTxnid` | string |  |
| `processingCharge` | string |  |
| `processingRatio` | string |  |
| `recAmount` | string |  |
| `riskLevel` | string |  |
| `riskTitle` | string |  |
| `shipAdd1` | object |  |
| `shipAdd2` | object |  |
| `shipCity` | object |  |
| `shipCountry` | object |  |
| `shipName` | object |  |
| `shipPostcode` | object |  |
| `shipState` | object |  |
| `statusCode` | string |  |
| `statusTitle` | string |  |
| `storeAmount` | string |  |
| `storeId` | string |  |
| `verifyStatus` | string |  |

## Native endpoint

Through the native aamarPay API, this operation is `GET /api/v1/trxcheck/request.php` (base URL `https://sandbox.aamarpay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-transaction.md) for the provider-specific parameters and requirements.

