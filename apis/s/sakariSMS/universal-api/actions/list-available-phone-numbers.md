# Sakari SMS: List Available Phone Numbers

Finds available phone numbers in Sakari SMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/list-available-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sakari SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/list-available-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/list-available-phone-numbers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | no | Phone number type |
| `postalCode` | string | no | Postal code for Number |
| `features` | string | no | Features for phone number |
| `contains` | string | no | What should be in the string |
| `areaCode` | string | no | Area Code for phone number |
| `areaCode` | string | no | Area Code for phone number |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "features": [
        "string"
      ],
      "number": "string",
      "price": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `features` | array<string> |  |
| `number` | string |  |
| `price` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Sakari SMS API, this operation is `GET /v1/accounts/:accountId/availablephonenumbers` (base URL `https://api.sakari.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-phone-numbers.md) for the provider-specific parameters and requirements.

