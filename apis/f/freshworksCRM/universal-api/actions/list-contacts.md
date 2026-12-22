# Freshworks CRM: List Contacts

Retrieves contacts from a view in Freshworks CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshworks CRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `viewId` | number | no | Numeric view identifier used for list queries. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        {
          "city": "string",
          "country": "string",
          "created_at": "2026-05-07T12:00:00.000Z",
          "custom_field": {
            "cf_customer_id": "string"
          },
          "display_name": "Ava Chen",
          "email": "ava@example.com",
          "emails": [
            {
              "value": "ava@example.com"
            }
          ],
          "first_name": "Ava",
          "id": 1,
          "is_deleted": true,
          "last_name": "Chen",
          "lead_score": 1,
          "links": {
            "conversations": "https://example.com"
          },
          "mcr_id": 1,
          "mobile_number": "string",
          "updated_at": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts[].city` | string |  |
| `contacts[].country` | string |  |
| `contacts[].created_at` | date |  |
| `contacts[].custom_field.cf_customer_id` | string |  |
| `contacts[].display_name` | string |  |
| `contacts[].email` | string |  |
| `contacts[].emails[].value` | string |  |
| `contacts[].first_name` | string |  |
| `contacts[].id` | number |  |
| `contacts[].is_deleted` | boolean |  |
| `contacts[].last_name` | string |  |
| `contacts[].lead_score` | number |  |
| `contacts[].links.conversations` | string |  |
| `contacts[].mcr_id` | number |  |
| `contacts[].mobile_number` | string |  |
| `contacts[].updated_at` | date |  |

## Native endpoint

Through the native Freshworks CRM API, this operation is `GET api/contacts/view/:view_id` (base URL `https://{{credentials.bundleAlias}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

