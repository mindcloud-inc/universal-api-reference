# More Good Reviews: List Customer Messages

Retrieves messages for a customer in More Good Reviews.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/list-customer-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a More Good Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/list-customer-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/list-customer-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The customer identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ask_id": 1,
      "channel": "string",
      "created_at": 1,
      "customer": {
        "color": "string",
        "gravatar": "string",
        "id": 1,
        "name": "Ava Chen",
        "uuid": "string"
      },
      "id": 1,
      "scheduled_at": 1,
      "template": {
        "channel": "string",
        "id": 1,
        "name": "Ava Chen",
        "slug": "string",
        "uuid": "string"
      },
      "updated_at": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ask_id` | number |  |
| `channel` | string |  |
| `created_at` | number |  |
| `customer.color` | string |  |
| `customer.gravatar` | string |  |
| `customer.id` | number |  |
| `customer.name` | string |  |
| `customer.uuid` | string |  |
| `id` | number |  |
| `scheduled_at` | number |  |
| `template.channel` | string |  |
| `template.id` | number |  |
| `template.name` | string |  |
| `template.slug` | string |  |
| `template.uuid` | string |  |
| `updated_at` | number |  |
| `uuid` | string |  |

## Native endpoint

Through the native More Good Reviews API, this operation is `GET /beacon/customers/:id/messages` (base URL `https://api.moregoodreviews.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-messages.md) for the provider-specific parameters and requirements.

