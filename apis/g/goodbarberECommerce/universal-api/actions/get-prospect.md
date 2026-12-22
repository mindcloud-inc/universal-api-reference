# Goodbarber eCommerce: Get Prospect



```
POST https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/get-prospect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goodbarber eCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/get-prospect/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/get-prospect/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | Unique ID of the User. Default: `1`. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "birthday": "string",
      "client_num": 1,
      "email": "ava@example.com",
      "first_name": "Ava",
      "internal_note": "string",
      "is_customer": true,
      "last_name": "Chen",
      "phone": "string",
      "shipping_addresses": [
        {}
      ],
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `birthday` | string | <div class="field_description">Prospect birth date.</div> |
| `client_num` | number | <div class="field_description">Number associated to the prospect.</div> |
| `email` | string | <div class="field_description">Email of the prospect.</div> |
| `first_name` | string | <div class="field_description">Prospect first name.</div> |
| `internal_note` | string | <div class="field_description">Notes about the prospect.</div> |
| `is_customer` | boolean | <div class="field_description">This attribute's value is <code>true</code> when the user is a customer, and <code>false</code> when the user is a prospect.</div> |
| `last_name` | string | <div class="field_description">Prospect last name.</div> |
| `phone` | string | <div class="field_description">Prospect phone number.</div> |
| `shipping_addresses` | array<object> | <div class="field_description">List of the prospect's shipping addresses</div> |
| `user_id` | number | <div class="field_description">ID of the user.</div> |

## Native endpoint

Through the native Goodbarber eCommerce API, this operation is `GET /publicapi/v2/general/customer/:webzine_id/prospect/:user_id/` (base URL `https://commerce.goodbarber.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-prospect.md) for the provider-specific parameters and requirements.

