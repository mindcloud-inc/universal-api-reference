# HigherGov: List People

Retrieves people from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-people/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-people/run', {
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
| `contactEmail` | string | no | Email address |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agency": {},
      "contact_email": "ava@example.com",
      "contact_first_name": "Ava",
      "contact_last_name": "Chen",
      "contact_name": "Ava Chen",
      "contact_phone": "string",
      "contact_title": "string",
      "contact_type": "string",
      "last_seen": "string",
      "path": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agency` | object |  |
| `contact_email` | string |  |
| `contact_first_name` | string |  |
| `contact_last_name` | string |  |
| `contact_name` | string |  |
| `contact_phone` | string |  |
| `contact_title` | string |  |
| `contact_type` | string |  |
| `last_seen` | string |  |
| `path` | string |  |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/people/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-people.md) for the provider-specific parameters and requirements.

