# DigiCert Universal API Examples

These examples use the MindCloud API key and DigiCert connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Details

Retrieves your CertCentral account details from DigiCert.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiCert/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiCert/actions/get-account-details/run', {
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
      "adminEmail": "ava@example.com",
      "balanceNegativeLimit": 1,
      "certCentralType": "string",
      "certTransparency": "string",
      "displayRep": true,
      "expressInstallEnabled": true,
      "id": 1,
      "isResellerCustomer": true,
      "makeRenewalCalls": true,
      "pricingModel": "string",
      "repEmail": "ava@example.com",
      "repName": "Ava Chen",
      "repPhone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Account Details action reference](actions/get-account-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/digiCert/latest/actions/get-account-details).
