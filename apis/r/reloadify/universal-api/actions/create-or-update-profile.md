# Reloadify: Create Or Update Profile

Creates or updates a profile in Reloadify by email.

```
POST https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/create-or-update-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reloadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/create-or-update-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "languageId": "string",
    "profile.id": "string",
    "profile.email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/create-or-update-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "languageId": "string",
      "profile.id": "string",
      "profile.email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `languageId` | string | yes | Reloadify language ID. |
| `profile.id` | string | yes | Profile identifier. |
| `profile.email` | string | yes | Profile email address. |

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

Through the native Reloadify API, this operation is `PUT /v2/languages/:language_id/profiles` (base URL `https://api.reloadify.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-profile.md) for the provider-specific parameters and requirements.

