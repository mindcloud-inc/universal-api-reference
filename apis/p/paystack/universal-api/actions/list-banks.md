# Paystack: List Banks



```
POST https://connect.mindcloud.co/v2/universal/apps/paystack/actions/list-banks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paystack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paystack/actions/list-banks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paystack/actions/list-banks/run', {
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
| `country` | string | no |  |
| `currency` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "code": "string",
      "country": "string",
      "currency": "string",
      "id": 1,
      "longcode": "string",
      "name": "Ava Chen",
      "slug": "string",
      "supports_transfer": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `code` | string |  |
| `country` | string |  |
| `currency` | string |  |
| `id` | number |  |
| `longcode` | string |  |
| `name` | string |  |
| `slug` | string |  |
| `supports_transfer` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Paystack API, this operation is `GET /bank` (base URL `https://api.paystack.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-banks.md) for the provider-specific parameters and requirements.

