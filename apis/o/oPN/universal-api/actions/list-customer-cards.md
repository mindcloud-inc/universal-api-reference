# OPN: List Customer Cards

Retrieves a list of cards for a customer from OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/list-customer-cards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/list-customer-cards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/list-customer-cards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The customer ID whose cards to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "from": "string",
      "limit": 1,
      "location": "string",
      "object": "string",
      "offset": 1,
      "order": "string",
      "to": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `from` | string |  |
| `limit` | number |  |
| `location` | string |  |
| `object` | string |  |
| `offset` | number |  |
| `order` | string |  |
| `to` | string |  |
| `total` | number |  |

## Native endpoint

Through the native OPN API, this operation is `GET /customers/:id/cards` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-customer-cards.md) for the provider-specific parameters and requirements.

