# Pinch Payments: List Payers

Retrieves payers from Pinch Payments.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/list-payers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinch Payments `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/list-payers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/list-payers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Optional string filter to search for payers by name or email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "companyName": "Ava Chen",
          "companyRegistrationNumber": "string",
          "country": "string",
          "countryCode": "string",
          "emailAddress": "ava@example.com",
          "firstName": "Ava",
          "id": "string",
          "lastName": "Chen",
          "metadata": "string",
          "mobileNumber": "string",
          "postcode": "string",
          "state": "string",
          "streetAddress": "string",
          "suburb": "string"
        }
      ],
      "page": 1,
      "pageSize": 1,
      "totalItems": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].companyName` | string |  |
| `data[].companyRegistrationNumber` | string |  |
| `data[].country` | string |  |
| `data[].countryCode` | string |  |
| `data[].emailAddress` | string |  |
| `data[].firstName` | string |  |
| `data[].id` | string |  |
| `data[].lastName` | string |  |
| `data[].metadata` | string |  |
| `data[].mobileNumber` | string |  |
| `data[].postcode` | string |  |
| `data[].state` | string |  |
| `data[].streetAddress` | string |  |
| `data[].suburb` | string |  |
| `page` | number |  |
| `pageSize` | number |  |
| `totalItems` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Pinch Payments API, this operation is `GET /payers` (base URL `https://api.getpinch.com.au/live`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payers.md) for the provider-specific parameters and requirements.

