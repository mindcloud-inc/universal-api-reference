# actiTIME: List Types of Work

Retrieves a list of types of work from actiTIME.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-types-of-work/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-types-of-work/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-types-of-work/run', {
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
| `archived` | boolean | no | Filter archived vs active types of work. |
| `billable` | boolean | no | Filter billable vs non-billable types of work. |
| `ids` | string | no | Comma-separated type of work ids to return. |
| `name` | string | no | Exact type of work name match, case-insensitive. |
| `sort` | string | no | Sorting tokens like +name or -name. |
| `words` | string | no | Return types of work containing all given words in the name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "billable": true,
      "default": true,
      "id": 1,
      "name": "Ava Chen",
      "rate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the type of work is archived. |
| `billable` | boolean | Whether the type of work is billable. |
| `default` | boolean | Whether the type of work is the default option. |
| `id` | number | Unique type of work identifier. |
| `name` | string | Type of work name. |
| `rate` | number | Hourly rate for the type of work. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /typesOfWork` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-types-of-work.md) for the provider-specific parameters and requirements.

