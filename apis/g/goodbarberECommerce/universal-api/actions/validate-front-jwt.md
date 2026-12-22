# Goodbarber eCommerce: Validate Front JWT



```
POST https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/validate-front-jwt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goodbarber eCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/validate-front-jwt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "11310",
    "jwt": "replace-me-front-jwt"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/validate-front-jwt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "11310",
      "jwt": "replace-me-front-jwt"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | Unique ID of the user against which the token should be validated. Default: `11310`. Example: `11310`. |
| `jwt` | string | yes | Token to validate. Default: `replace-me-front-jwt`. Example: `replace-me-front-jwt`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "is_anonymous": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `is_anonymous` | boolean | <div class="field_description">Indicates whether the user associated with the token is anonymous or not.</div> |

## Native endpoint

Through the native Goodbarber eCommerce API, this operation is `POST /publicapi/v2/general/customer/:webzine_id/auth/validate/` (base URL `https://commerce.goodbarber.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-front-jwt.md) for the provider-specific parameters and requirements.

