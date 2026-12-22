# ServiceM8: Get Client



```
POST https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/get-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceM8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/get-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/get-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Record UUID of the client to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abnNumber": "string",
      "active": 1,
      "address": "string",
      "addressCity": "string",
      "addressCountry": "string",
      "addressPostcode": "string",
      "addressState": "string",
      "addressStreet": "string",
      "badges": "string",
      "billingAddress": "string",
      "billingAttention": "string",
      "editDate": "2026-05-07T12:00:00.000Z",
      "faxNumber": "string",
      "isIndividual": 1,
      "name": "Ava Chen",
      "paymentTerms": "string",
      "taxRateUuid": "string",
      "uuid": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abnNumber` | string |  |
| `active` | number |  |
| `address` | string |  |
| `addressCity` | string |  |
| `addressCountry` | string |  |
| `addressPostcode` | string |  |
| `addressState` | string |  |
| `addressStreet` | string |  |
| `badges` | string |  |
| `billingAddress` | string |  |
| `billingAttention` | string |  |
| `editDate` | date |  |
| `faxNumber` | string |  |
| `isIndividual` | number |  |
| `name` | string |  |
| `paymentTerms` | string |  |
| `taxRateUuid` | string |  |
| `uuid` | string |  |
| `website` | string |  |

## Native endpoint

Through the native ServiceM8 API, this operation is `GET /api_1.0/company/:uuid.json` (base URL `https://api.servicem8.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client.md) for the provider-specific parameters and requirements.

