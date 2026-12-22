# Viewpoint Spectrum Universal API Examples

These examples use the MindCloud API key and Viewpoint Spectrum connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Vendors



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/list-vendors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/list-vendors/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "accountReference": "string",
      "address1": "string",
      "address2": "string",
      "city": "string",
      "companyCode": "string",
      "discountPercent": 1,
      "discountTermDays": 1,
      "discountTerms": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "name": "Ava Chen",
      "paymentAddress1": "string",
      "paymentAddress2": "string",
      "paymentCity": "string",
      "paymentLocationName": "Ava Chen",
      "paymentState": "string",
      "paymentTermDays": 1,
      "paymentTerms": "string",
      "paymentZip": "string",
      "phone": "string",
      "purchaseAddress1": "string",
      "purchaseAddress2": "string",
      "purchaseCity": "string",
      "purchaseLocationName": "Ava Chen",
      "purchaseState": "string",
      "purchaseZip": "string",
      "state": "string",
      "vendorCode": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Vendors action reference](actions/list-vendors.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/viewpointSpectrum/latest/actions/list-vendors).

## Add Cash Receipts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/add-cash-receipts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "Company_Code": "string",
    "Customer_Code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/add-cash-receipts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "Company_Code": "string",
      "Customer_Code": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Cash Receipts action reference](actions/add-cash-receipts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/viewpointSpectrum/latest/actions/add-cash-receipts).
