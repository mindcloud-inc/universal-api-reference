# Heymarket SMS: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Heymarket SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Contact id to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigned_user_id": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "creator_id": 1,
      "display_name": "Ava Chen",
      "email": "ava@example.com",
      "first": "string",
      "id": 1,
      "last": "string",
      "op": "string",
      "phone": "string",
      "rev": 1,
      "shared": true,
      "team_id": 1,
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigned_user_id` | number |  |
| `created` | date |  |
| `creator_id` | number |  |
| `display_name` | string |  |
| `email` | string |  |
| `first` | string |  |
| `id` | number |  |
| `last` | string |  |
| `op` | string |  |
| `phone` | string |  |
| `rev` | number |  |
| `shared` | boolean |  |
| `team_id` | number |  |
| `updated` | date |  |

## Native endpoint

Through the native Heymarket SMS API, this operation is `GET /v1/contact/:id` (base URL `https://api.heymarket.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

