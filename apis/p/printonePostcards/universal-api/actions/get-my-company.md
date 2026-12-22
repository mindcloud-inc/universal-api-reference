# Print.one Postcards: Get My Company

Retrieves your company details from Print.one Postcards.

```
POST https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-my-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Print.one Postcards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-my-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-my-company/run', {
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
      "canBeBilled": true,
      "city": "string",
      "cocNumber": "string",
      "companyName": "Ava Chen",
      "country": "string",
      "createdAt": "string",
      "email": "ava@example.com",
      "emailVerifiedAt": "ava@example.com",
      "financialContactEmail": "ava@example.com",
      "financialContactName": "Ava Chen",
      "firstName": "Ava",
      "forceTwoFactor": true,
      "houseNumber": "string",
      "iban": "string",
      "id": "string",
      "invoiceEmail": "ava@example.com",
      "invoicingPolicy": "string",
      "lastLoginAt": "string",
      "lastName": "Chen",
      "phoneNumber": "string",
      "phonePrefix": "string",
      "planId": "string",
      "postalCode": "string",
      "postpaidLimit": 1,
      "region": "string",
      "returnAddressee": "string",
      "returnCity": "string",
      "returnCountry": "string",
      "returnHouseNumber": "string",
      "returnPostalCode": "string",
      "returnStreet": "string",
      "secondAddressLine": "string",
      "street": "string",
      "technicalContactEmail": "ava@example.com",
      "technicalContactName": "Ava Chen",
      "updatedAt": "string",
      "vatNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canBeBilled` | boolean |  |
| `city` | string |  |
| `cocNumber` | string |  |
| `companyName` | string |  |
| `country` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `emailVerifiedAt` | string |  |
| `financialContactEmail` | string |  |
| `financialContactName` | string |  |
| `firstName` | string |  |
| `forceTwoFactor` | boolean |  |
| `houseNumber` | string |  |
| `iban` | string |  |
| `id` | string |  |
| `invoiceEmail` | string |  |
| `invoicingPolicy` | string |  |
| `lastLoginAt` | string |  |
| `lastName` | string |  |
| `phoneNumber` | string |  |
| `phonePrefix` | string |  |
| `planId` | string |  |
| `postalCode` | string |  |
| `postpaidLimit` | number |  |
| `region` | string |  |
| `returnAddressee` | string |  |
| `returnCity` | string |  |
| `returnCountry` | string |  |
| `returnHouseNumber` | string |  |
| `returnPostalCode` | string |  |
| `returnStreet` | string |  |
| `secondAddressLine` | string |  |
| `street` | string |  |
| `technicalContactEmail` | string |  |
| `technicalContactName` | string |  |
| `updatedAt` | string |  |
| `vatNumber` | string |  |

## Native endpoint

Through the native Print.one Postcards API, this operation is `GET /v2/companies/me` (base URL `https://api.print.one`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-company.md) for the provider-specific parameters and requirements.

