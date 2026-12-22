# Superchat: List Contacts for Contact List

Retrieves contacts for a Superchat contact list.

```
POST https://connect.mindcloud.co/v2/universal/apps/superchat/actions/list-contacts-for-contact-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Superchat `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superchat/actions/list-contacts-for-contact-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contact_list_id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superchat/actions/list-contacts-for-contact-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contact_list_id": "string"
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
| `contact_list_id` | string | yes | The unique identifier of the contact list |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `before` | string | no | Specify the cursor before which objects should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "custom_attributes": {
        "id": "string",
        "name": "Ava Chen",
        "type": "string",
        "url": "https://example.com",
        "value": "string"
      },
      "first_name": "Ava",
      "gender": "string",
      "handles": {
        "id": "string",
        "type": "string",
        "value": "string"
      },
      "id": "string",
      "last_name": "Chen",
      "updated_at": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `custom_attributes` | array<object> |  |
| `custom_attributes.id` | string |  |
| `custom_attributes.name` | string |  |
| `custom_attributes.type` | string |  |
| `custom_attributes.url` | string |  |
| `custom_attributes.value` | string |  |
| `first_name` | string |  |
| `gender` | string |  |
| `handles` | array<object> |  |
| `handles.id` | string |  |
| `handles.type` | string |  |
| `handles.value` | string |  |
| `id` | string |  |
| `last_name` | string |  |
| `updated_at` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Superchat API, this operation is `GET /contact-lists/{contact_list_id}/contacts` (base URL `https://api.superchat.com/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts-for-contact-list.md) for the provider-specific parameters and requirements.

