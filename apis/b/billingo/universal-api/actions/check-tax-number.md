# Billingo: Check Tax Number

Retrieves tax number validation details from Billingo.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/check-tax-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/check-tax-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taxNumber": "12345678-1-42"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/check-tax-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taxNumber": "12345678-1-42"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taxNumber` | string | yes | Tax number to validate. Default: `12332222-1-12`. Example: `12345678-1-42`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": "string",
      "tax_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string |  |
| `tax_number` | string |  |

## Native endpoint

Through the native Billingo API, this operation is `GET /utils/check-tax-number/:taxNumber` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-tax-number.md) for the provider-specific parameters and requirements.

