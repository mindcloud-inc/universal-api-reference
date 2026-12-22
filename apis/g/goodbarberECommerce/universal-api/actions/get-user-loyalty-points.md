# Goodbarber eCommerce: Get User Loyalty Points



```
POST https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/get-user-loyalty-points/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goodbarber eCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/get-user-loyalty-points/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/get-user-loyalty-points/run', {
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
| `userId` | number | yes | Unique ID of the user. Default: `1`. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "points_count": 1,
      "points_expiry_dt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `points_count` | number | <div class="field_description">Amount of loyalty points the user has accumulated.</div> |
| `points_expiry_dt` | string | <div class="field_description">Expiration date of the user loyalty points with format <code>%Y-%m-%dT%H:%M:%SZ</code></div> |

## Native endpoint

Through the native Goodbarber eCommerce API, this operation is `GET /publicapi/v2/general/marketing/:webzine_id/loyalty/user/:user_id/` (base URL `https://commerce.goodbarber.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-loyalty-points.md) for the provider-specific parameters and requirements.

