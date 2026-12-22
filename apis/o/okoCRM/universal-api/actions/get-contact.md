# OkoCRM: Get contact

Retrieves contact details from OkoCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/okoCRM/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OkoCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/okoCRM/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contact_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/okoCRM/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contact_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contact_id` | number | yes | The OkoCRM contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author_id": 1,
      "avatar_url": "https://example.com",
      "city_id": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "date_born": "2026-05-07T12:00:00.000Z",
      "emails": [
        {}
      ],
      "id": 1,
      "initials": "string",
      "name": "Ava Chen",
      "phones": [
        {}
      ],
      "source_id": 1,
      "tabs": [
        {}
      ],
      "tags": [
        {}
      ],
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author_id` | number |  |
| `avatar_url` | string |  |
| `city_id` | number |  |
| `created_at` | date |  |
| `date_born` | date |  |
| `emails` | array<object> |  |
| `id` | number |  |
| `initials` | string |  |
| `name` | string |  |
| `phones` | array<object> |  |
| `source_id` | number |  |
| `tabs` | array<object> |  |
| `tags` | array<object> |  |
| `updated_at` | date |  |
| `url` | string |  |
| `user_id` | number |  |

## Native endpoint

Through the native OkoCRM API, this operation is `GET /contacts/[:contact_id]/` (base URL `https://api.okocrm.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

