# Pledge: List Donations

Retrieves donations from Pledge.

```
POST https://connect.mindcloud.co/v2/universal/apps/pledge/actions/list-donations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pledge `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pledge/actions/list-donations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pledge/actions/list-donations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "amount": "string",
      "beneficiaries": [
        {
          "alias": "string",
          "amount": "string",
          "cause": "string",
          "causes": [
            {
              "id": 1,
              "name": "Ava Chen",
              "parentId": {}
            }
          ],
          "city": "string",
          "country": "string",
          "disbursementType": "string",
          "id": "string",
          "lat": "string",
          "logoUrl": "https://example.com",
          "lon": "string",
          "mission": "string",
          "name": "Ava Chen",
          "ngoId": "string",
          "postalCode": "string",
          "profileUrl": "https://example.com",
          "region": "string",
          "street1": "string",
          "street2": "string",
          "sustainableDevelopmentGoals": [
            {
              "id": 1,
              "name": "Ava Chen"
            }
          ],
          "type": "string",
          "usdAmount": "string",
          "websiteUrl": "https://example.com"
        }
      ],
      "createdAt": "string",
      "currency": "string",
      "donationAmount": "string",
      "donationUsdAmount": "string",
      "email": "ava@example.com",
      "externalId": {},
      "feeUsdAmount": "string",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "metadata": {},
      "organizationId": "string",
      "organizationName": "Ava Chen",
      "phoneNumber": {},
      "status": "string",
      "tipAmount": "string",
      "tipUsdAmount": "string",
      "updatedAt": "string",
      "usdAmount": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `beneficiaries[].alias` | string |  |
| `beneficiaries[].amount` | string |  |
| `beneficiaries[].cause` | string |  |
| `beneficiaries[].causes[].id` | number |  |
| `beneficiaries[].causes[].name` | string |  |
| `beneficiaries[].causes[].parentId` | object |  |
| `beneficiaries[].city` | string |  |
| `beneficiaries[].country` | string |  |
| `beneficiaries[].disbursementType` | string |  |
| `beneficiaries[].id` | string |  |
| `beneficiaries[].lat` | string |  |
| `beneficiaries[].logoUrl` | string |  |
| `beneficiaries[].lon` | string |  |
| `beneficiaries[].mission` | string |  |
| `beneficiaries[].name` | string |  |
| `beneficiaries[].ngoId` | string |  |
| `beneficiaries[].postalCode` | string |  |
| `beneficiaries[].profileUrl` | string |  |
| `beneficiaries[].region` | string |  |
| `beneficiaries[].street1` | string |  |
| `beneficiaries[].street2` | string |  |
| `beneficiaries[].sustainableDevelopmentGoals[].id` | number |  |
| `beneficiaries[].sustainableDevelopmentGoals[].name` | string |  |
| `beneficiaries[].type` | string |  |
| `beneficiaries[].usdAmount` | string |  |
| `beneficiaries[].websiteUrl` | string |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `donationAmount` | string |  |
| `donationUsdAmount` | string |  |
| `email` | string |  |
| `externalId` | object |  |
| `feeUsdAmount` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `metadata` | object |  |
| `organizationId` | string |  |
| `organizationName` | string |  |
| `phoneNumber` | object |  |
| `status` | string |  |
| `tipAmount` | string |  |
| `tipUsdAmount` | string |  |
| `updatedAt` | string |  |
| `usdAmount` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Pledge API, this operation is `GET /donations` (base URL `https://api.pledge.to/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-donations.md) for the provider-specific parameters and requirements.

