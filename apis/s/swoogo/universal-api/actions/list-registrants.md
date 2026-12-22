# Swoogo: List Registrants



```
POST https://connect.mindcloud.co/v2/universal/apps/swoogo/actions/list-registrants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swoogo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swoogo/actions/list-registrants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swoogo/actions/list-registrants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": 1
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
| `eventId` | list<number> | yes | The event whose registrants you want to list. |
| `search` | string | no | Swoogo search conditions, for example registration_status=confirmed or email=*@example.com*. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | number | no | Retrieve only these positive registrant IDs; maximum 100 IDs. Accepts multiple values in one string, delimited by `,`. |
| `fields` | string | no | Fields to return. If omitted, Swoogo returns ID, first name, and last name. Accepts multiple values in one string, delimited by `,`. |
| `expand` | list<string> | no | Include related address objects. One of: `billingAddress`, `homeAddress`, `workAddress`. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |

## Native endpoint

Through the native Swoogo API, this operation is `GET /registrants` (base URL `https://api.swoogo.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-registrants.md) for the provider-specific parameters and requirements.

