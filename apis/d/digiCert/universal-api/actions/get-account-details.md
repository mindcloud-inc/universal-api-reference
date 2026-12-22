# DigiCert: Get Account Details

Retrieves your CertCentral account details from DigiCert.

```
POST https://connect.mindcloud.co/v2/universal/apps/digiCert/actions/get-account-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DigiCert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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



## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminEmail` | string | Account admin email addresses. |
| `balanceNegativeLimit` | number | Negative balance limit. |
| `certCentralType` | string | CertCentral account type. |
| `certTransparency` | string | Certificate transparency behavior. |
| `displayRep` | boolean | Whether the account manager is shown in CertCentral. |
| `expressInstallEnabled` | boolean | Whether express install is enabled. |
| `id` | number | Account ID. |
| `isResellerCustomer` | boolean | Whether the account is a reseller customer. |
| `makeRenewalCalls` | boolean | Whether renewal calls are enabled. |
| `pricingModel` | string | Current pricing model. |
| `repEmail` | string | Account manager email. |
| `repName` | string | Account manager name. |
| `repPhone` | string | Account manager phone number. |

## Native endpoint

Through the native DigiCert API, this operation is `GET /account` (base URL `https://www.digicert.com/services/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-details.md) for the provider-specific parameters and requirements.

