# ClustDoc: Search Contacts By Email



```
POST https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-contacts-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClustDoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-contacts-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/search-contacts-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Contact email address to match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "company": "string",
      "company_id": 1,
      "display_name": "Ava Chen",
      "email": "ava@example.com",
      "firstname": "Ava",
      "full_name": "Ava Chen",
      "id": 1,
      "initials": "string",
      "lastname": "Chen",
      "phone": "string",
      "team_id": 1,
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `company` | string |  |
| `company_id` | number |  |
| `display_name` | string |  |
| `email` | string |  |
| `firstname` | string |  |
| `full_name` | string |  |
| `id` | number |  |
| `initials` | string |  |
| `lastname` | string |  |
| `phone` | string |  |
| `team_id` | number |  |
| `updated_at` | string |  |

## Native endpoint

Through the native ClustDoc API, this operation is `GET /contacts` (base URL `https://api.clustdoc.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts-by-email.md) for the provider-specific parameters and requirements.

