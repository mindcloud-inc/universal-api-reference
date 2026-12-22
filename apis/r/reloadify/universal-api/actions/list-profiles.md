# Reloadify: List Profiles

Retrieves profiles from Reloadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/list-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reloadify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/list-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language_id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/list-profiles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language_id": "string"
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
| `created_after` | string | no | Only return profiles created after this datetime. |
| `created_before` | string | no | Only return profiles created before this datetime. |
| `emails[]` | string | no | Only return profiles matching these email addresses. |
| `language_id` | string | yes | Language ID from the Reloadify language resource. |
| `updated_after` | string | no | Only return profiles updated after this datetime. |
| `updated_before` | string | no | Only return profiles updated before this datetime. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "birthdate": "string",
      "city": "string",
      "company_name": "Ava Chen",
      "country_code": "string",
      "custom_attributes": [
        {}
      ],
      "double_opt_in": true,
      "email": "ava@example.com",
      "first_name": "Ava",
      "gender": "string",
      "housenumber": "string",
      "id": "string",
      "is_company": true,
      "is_registered": true,
      "last_name": "Chen",
      "middle_name": "Ava Chen",
      "province": "string",
      "street": "string",
      "subscribed_to_newsletter": true,
      "subscribed_to_newsletter_at": "string",
      "tags": [
        "string"
      ],
      "telephone": "string",
      "unsubscribed": true,
      "zipcode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `birthdate` | string |  |
| `city` | string |  |
| `company_name` | string |  |
| `country_code` | string |  |
| `custom_attributes` | array<object> |  |
| `double_opt_in` | boolean |  |
| `email` | string |  |
| `first_name` | string |  |
| `gender` | string |  |
| `housenumber` | string |  |
| `id` | string |  |
| `is_company` | boolean |  |
| `is_registered` | boolean |  |
| `last_name` | string |  |
| `middle_name` | string |  |
| `province` | string |  |
| `street` | string |  |
| `subscribed_to_newsletter` | boolean |  |
| `subscribed_to_newsletter_at` | string |  |
| `tags` | array<string> |  |
| `telephone` | string |  |
| `unsubscribed` | boolean |  |
| `zipcode` | string |  |

## Native endpoint

Through the native Reloadify API, this operation is `GET /v2/languages/:language_id/profiles` (base URL `https://api.reloadify.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-profiles.md) for the provider-specific parameters and requirements.

