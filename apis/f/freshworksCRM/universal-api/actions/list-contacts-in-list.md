# Freshworks CRM: List Contacts In List

Retrieves contacts from a list in Freshworks CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contacts-in-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshworks CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contacts-in-list/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contacts-in-list/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        [
          {}
        ]
      ],
      "meta": {
        "total": 1,
        "total_pages": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts[]` | array<object> |  |
| `meta.total` | number |  |
| `meta.total_pages` | number |  |

## Native endpoint

Through the native Freshworks CRM API, this operation is `GET /api/contacts/lists/:id` (base URL `https://{{credentials.bundleAlias}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts-in-list.md) for the provider-specific parameters and requirements.

