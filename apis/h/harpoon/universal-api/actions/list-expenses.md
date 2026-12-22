# Harpoon: List Expenses

Retrieves expenses from Harpoon.

```
POST https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-expenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harpoon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-expenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-expenses/run', {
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
| `startDate` | date | no |  |
| `endDate` | date | no |  |
| `clients[]` | array<number> | no |  |
| `projects[]` | array<number> | no |  |
| `categories[]` | array<number> | no |  |
| `status` | string | no |  |
| `search` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "category": {},
      "category_id": "string",
      "client": {},
      "client_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "date": "2026-05-07T12:00:00.000Z",
      "date_formatted": "string",
      "description": "string",
      "id": "string",
      "project": {},
      "project_id": "string",
      "status": "string",
      "team_id": "string",
      "vendor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `category` | object |  |
| `category_id` | string |  |
| `client` | object |  |
| `client_id` | string |  |
| `created_at` | date |  |
| `date` | date |  |
| `date_formatted` | string |  |
| `description` | string |  |
| `id` | string |  |
| `project` | object |  |
| `project_id` | string |  |
| `status` | string |  |
| `team_id` | string |  |
| `vendor` | string |  |

## Native endpoint

Through the native Harpoon API, this operation is `GET /expenses` (base URL `https://app.harpoonapp.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-expenses.md) for the provider-specific parameters and requirements.

