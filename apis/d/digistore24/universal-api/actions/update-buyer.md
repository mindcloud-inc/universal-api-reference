# Digistore24: Update Buyer

Updates an existing buyer in Digistore24.

```
POST https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/update-buyer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digistore24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/update-buyer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "buyerId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/update-buyer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "buyerId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `buyerId` | number | yes | Buyer ID |
| `email` | string | no | Buyer email address |
| `firstName` | string | no | Buyer first name |
| `lastName` | string | no | Buyer last name |
| `salutation` | string | no | Buyer salutation |
| `title` | string | no | Buyer title |
| `company` | string | no | Buyer company |
| `streetName` | string | no | Street name |
| `streetNumber` | string | no | Street number |
| `phoneNumber` | string | no | Phone number |
| `city` | string | no | City |
| `zipcode` | string | no | ZIP or postal code |
| `state` | string | no | State or province |
| `country` | string | no | ISO country code |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Digistore24 API returns.

## Native endpoint

Through the native Digistore24 API, this operation is `PUT /updateBuyer` (base URL `https://www.digistore24.com/api/call`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-buyer.md) for the provider-specific parameters and requirements.

