# ProProfs Project: Get Company

Retrieves company details from ProProfs Project.

```
POST https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/get-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProProfs Project `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/get-company/run', {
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
      "address1": "string",
      "address2": "string",
      "autoIds": "string",
      "billingEmail": "ava@example.com",
      "city": "string",
      "companyId": "string",
      "companyName": "Ava Chen",
      "country": "string",
      "currency": "string",
      "customCss": "string",
      "customHeaderBg": "string",
      "dateCreated": "string",
      "dateOrder": "string",
      "defaultOrder": "string",
      "domain": "string",
      "estimateEmailTemplate": "ava@example.com",
      "estimateFooter": "string",
      "firstDay": "string",
      "invoiceEmailTemplate": "ava@example.com",
      "invoiceFooter": "string",
      "language": "string",
      "logo": "string",
      "phone": "string",
      "postcode": "string",
      "progressType": "string",
      "roundBillableHours": "string",
      "signature": "string",
      "state": "string",
      "superuserId": "string",
      "timezone": "string",
      "users": [
        {
          "userId": "string",
          "userName": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address1` | string |  |
| `address2` | string |  |
| `autoIds` | string |  |
| `billingEmail` | string |  |
| `city` | string |  |
| `companyId` | string |  |
| `companyName` | string |  |
| `country` | string |  |
| `currency` | string |  |
| `customCss` | string |  |
| `customHeaderBg` | string |  |
| `dateCreated` | string |  |
| `dateOrder` | string |  |
| `defaultOrder` | string |  |
| `domain` | string |  |
| `estimateEmailTemplate` | string |  |
| `estimateFooter` | string |  |
| `firstDay` | string |  |
| `invoiceEmailTemplate` | string |  |
| `invoiceFooter` | string |  |
| `language` | string |  |
| `logo` | string |  |
| `phone` | string |  |
| `postcode` | string |  |
| `progressType` | string |  |
| `roundBillableHours` | string |  |
| `signature` | string |  |
| `state` | string |  |
| `superuserId` | string |  |
| `timezone` | string |  |
| `users[].userId` | string |  |
| `users[].userName` | string |  |

## Native endpoint

Through the native ProProfs Project API, this operation is `GET /company` (base URL `https://api.projectbubble.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company.md) for the provider-specific parameters and requirements.

