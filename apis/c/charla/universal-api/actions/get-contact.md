# Charla: Get Contact

Retrieves a contact from Charla.

```
POST https://connect.mindcloud.co/v2/universal/apps/charla/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Charla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/charla/actions/get-contact/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/charla/actions/get-contact/run', {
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
| `id` | string | yes | The contact ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browser_language": "string",
      "country_code": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "id": "string",
      "ip": "string",
      "last_seen_at": "2026-05-07T12:00:00.000Z",
      "location": "string",
      "name": "Ava Chen",
      "phone": "string",
      "platform": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browser_language` | string |  |
| `country_code` | string |  |
| `created_at` | date |  |
| `email` | string |  |
| `id` | string |  |
| `ip` | string |  |
| `last_seen_at` | date |  |
| `location` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `platform` | string |  |

## Native endpoint

Through the native Charla API, this operation is `GET /contacts/:id` (base URL `https://api.charla.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

