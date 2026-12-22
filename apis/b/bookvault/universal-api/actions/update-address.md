# Bookvault: Update Address

Updates an existing address in Bookvault.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/update-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/update-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": {},
    "commonAddrId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/update-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": {},
      "commonAddrId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | object | yes | Updated address payload for the selected Bookvault address. |
| `commonAddrId` | number | yes | Bookvault common address ID to update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Address1": "string",
      "Addressee": "string",
      "CommonAddrID": 1,
      "Company": "string",
      "Country": {},
      "Email": "ava@example.com",
      "Postcode": "string",
      "Town": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Address1` | string |  |
| `Addressee` | string |  |
| `CommonAddrID` | number |  |
| `Company` | string |  |
| `Country` | object |  |
| `Email` | string |  |
| `Postcode` | string |  |
| `Town` | string |  |

## Native endpoint

Through the native Bookvault API, this operation is `PUT /Addresses` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-address.md) for the provider-specific parameters and requirements.

