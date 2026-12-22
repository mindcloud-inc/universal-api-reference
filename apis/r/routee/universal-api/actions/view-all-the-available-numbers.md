# Routee: View all the available numbers

Retrieves all the available numbers from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-all-the-available-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-all-the-available-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-all-the-available-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | The country of the recipient in ISO 3166-1 alpha 2 format. |
| `service` | string | no | The available services are "Sms" and "Voice" (case sensitive) |
| `page` | number | no | The page number to retrieve, default value is 0 (meaning the first page). |
| `size` | number | no | The number of items to retrieve, default value is 20. |
| `sort` | string | no | The field name that will be used to sort the results. |
| `areaCode` | number | no | Area code is a 3-digit prefix applied only for US numbers(1-xxx-123456). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        [
          {}
        ]
      ],
      "first": true,
      "last": true,
      "number": 1,
      "numberOfElements": 1,
      "size": 1,
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content[]` | array<object> |  |
| `content[].activationCosts` | object |  |
| `content[].activationCosts.currency` | string |  |
| `content[].activationCosts.price` | number |  |
| `content[].chargeInterval` | number |  |
| `content[].country` | string |  |
| `content[].inboundCosts[]` | array<object> |  |
| `content[].inboundCosts[].currency` | string |  |
| `content[].inboundCosts[].price` | number |  |
| `content[].inboundCosts[].service` | string |  |
| `content[].monthlyCosts` | object |  |
| `content[].monthlyCosts.currency` | string |  |
| `content[].monthlyCosts.price` | number |  |
| `content[].msisdn` | string |  |
| `content[].services[]` | array<string> |  |
| `content[].tollFree` | boolean |  |
| `first` | boolean |  |
| `last` | boolean |  |
| `number` | number |  |
| `numberOfElements` | number |  |
| `size` | number |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Routee API, this operation is `GET /numbers/available` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-all-the-available-numbers.md) for the provider-specific parameters and requirements.

