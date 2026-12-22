# BoxHero: Get Partner

Retrieves a partner from BoxHero.

```
POST https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-partner/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoxHero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-partner/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "partnerId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-partner/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "partnerId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `partnerId` | number | yes | Unique identifier for the partner |

## Response

```json
{
  "success": true,
  "data": [
    {
      "item": {
        "address": "string",
        "email": "ava@example.com",
        "id": 1,
        "memo": "string",
        "name": "Ava Chen",
        "phone": "string",
        "type": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `item.address` | string |  |
| `item.email` | string |  |
| `item.id` | number |  |
| `item.memo` | string |  |
| `item.name` | string |  |
| `item.phone` | string |  |
| `item.type` | number |  |

## Native endpoint

Through the native BoxHero API, this operation is `GET /v1/partners/:partner_id` (base URL `https://rest.boxhero-app.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-partner.md) for the provider-specific parameters and requirements.

