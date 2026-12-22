# Atera: Get customer

Retrieves a customer from Atera by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atera `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | System customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Country": "string",
      "CreatedOn": "string",
      "CustomerID": 1,
      "CustomerName": "Ava Chen",
      "LastModified": "string",
      "Latitude": 1,
      "Longitude": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Country` | string |  |
| `CreatedOn` | string |  |
| `CustomerID` | number |  |
| `CustomerName` | string |  |
| `LastModified` | string |  |
| `Latitude` | number |  |
| `Longitude` | number |  |

## Native endpoint

Through the native Atera API, this operation is `GET /api/v3/customers/:customerId` (base URL `https://app.atera.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

