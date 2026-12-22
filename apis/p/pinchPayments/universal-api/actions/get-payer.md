# Pinch Payments: Get Payer

Retrieves a payer from Pinch Payments.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/get-payer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinch Payments `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/get-payer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/get-payer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Payer ID in pyr_XXXXXXXXXXXXX format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agreements": [
        {}
      ],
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
      "sources": [
        {}
      ],
      "state": "string",
      "streetAddress": "string",
      "suburb": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agreements` | array<object> |  |
| `companyName` | string |  |
| `companyRegistrationNumber` | string |  |
| `country` | string |  |
| `countryCode` | string |  |
| `emailAddress` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `metadata` | string |  |
| `mobileNumber` | string |  |
| `postcode` | string |  |
| `sources` | array<object> |  |
| `state` | string |  |
| `streetAddress` | string |  |
| `suburb` | string |  |

## Native endpoint

Through the native Pinch Payments API, this operation is `GET /payers/[:id]` (base URL `https://api.getpinch.com.au/live`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payer.md) for the provider-specific parameters and requirements.

