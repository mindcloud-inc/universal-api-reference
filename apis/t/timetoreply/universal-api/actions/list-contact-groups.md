# Timetoreply: List Contact Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-contact-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetoreply `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-contact-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-contact-groups/run', {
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
| `search` | string | no | Filter contact groups by a search term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company_id": 1,
      "crm_type": "string",
      "customer_domains": [
        "string"
      ],
      "customer_emails": [
        "ava@example.com"
      ],
      "id": 1,
      "name": "Ava Chen",
      "search_string": "string",
      "user_permissions": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_id` | number |  |
| `crm_type` | string |  |
| `customer_domains` | array |  |
| `customer_emails` | array |  |
| `id` | number |  |
| `name` | string |  |
| `search_string` | string |  |
| `user_permissions` | array |  |

## Native endpoint

Through the native Timetoreply API, this operation is `GET /api/entities/contact-groups` (base URL `https://portal.timetoreply.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contact-groups.md) for the provider-specific parameters and requirements.

