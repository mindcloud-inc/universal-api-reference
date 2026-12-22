# BoxHero: Create Partner

Creates a new partner in BoxHero.

```
POST https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/create-partner/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoxHero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/create-partner/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/create-partner/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | no | Address of the partner |
| `email` | string | no | Email address of the partner |
| `memo` | string | no | Notes for the partner |
| `name` | string | no | Name of the partner |
| `phone` | string | no | Contact number of the partner |
| `type` | number | yes | Type of partner: 0 supplier, 1 customer |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |

## Native endpoint

Through the native BoxHero API, this operation is `POST /v1/partners` (base URL `https://rest.boxhero-app.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-partner.md) for the provider-specific parameters and requirements.

