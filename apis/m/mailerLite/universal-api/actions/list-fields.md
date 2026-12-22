# MailerLite: List Fields

Retrieves all subscriber fields from MailerLite.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerLite `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/list-fields/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/list-fields/run', {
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
| `filter.keyword` | string | no | Returns partial matches for the field name. Example: `country`. |
| `filter.type` | string | no | Field type to include. Example: `text`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sort` | string | no | Sort by name or type. Prefix with - for descending. Example: `-name`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "isDefault": true,
      "key": "string",
      "name": "Ava Chen",
      "type": "string",
      "usedInAutomations": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `isDefault` | boolean |  |
| `key` | string |  |
| `name` | string |  |
| `type` | string |  |
| `usedInAutomations` | boolean |  |

## Native endpoint

Through the native MailerLite API, this operation is `GET /fields` (base URL `https://connect.mailerlite.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

