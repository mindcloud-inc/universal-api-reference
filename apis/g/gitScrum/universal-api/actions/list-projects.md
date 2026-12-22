# GitScrum: List Projects

Retrieves a list of GitScrum projects.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitScrum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companySlug` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "background": "string",
      "background_thumb": "string",
      "budget": 1,
      "budget_used": 1,
      "category_id": 1,
      "code": "string",
      "company": {},
      "contact_company": {},
      "contact_company_id": 1,
      "created_at": {},
      "dates": {},
      "id": 1,
      "labels": [
        {}
      ],
      "logo": "string",
      "name": "Ava Chen",
      "owner": {},
      "percent": 1,
      "proposal": {},
      "pure_name": "Ava Chen",
      "recurring": true,
      "slug": "string",
      "stats": {},
      "status": {},
      "users": [
        {}
      ],
      "uuid": "string",
      "visibility": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `background` | string |  |
| `background_thumb` | string |  |
| `budget` | number |  |
| `budget_used` | number |  |
| `category_id` | number |  |
| `code` | string |  |
| `company` | object |  |
| `contact_company` | object |  |
| `contact_company_id` | number |  |
| `created_at` | object |  |
| `dates` | object |  |
| `id` | number |  |
| `labels` | array<object> |  |
| `logo` | string |  |
| `name` | string |  |
| `owner` | object |  |
| `percent` | number |  |
| `proposal` | object |  |
| `pure_name` | string |  |
| `recurring` | boolean |  |
| `slug` | string |  |
| `stats` | object |  |
| `status` | object |  |
| `users` | array<object> |  |
| `uuid` | string |  |
| `visibility` | object |  |

## Native endpoint

Through the native GitScrum API, this operation is `GET /projects` (base URL `https://services.gitscrum.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

