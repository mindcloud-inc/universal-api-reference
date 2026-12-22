# Rentman: List Contact Persons



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-contact-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-contact-persons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-contact-persons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
| `id` | number | yes | Numeric Rentman contact identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "contact": "string",
      "country": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "custom": {},
      "displayname": "Ava Chen",
      "email": "ava@example.com",
      "firstname": "Ava",
      "function": "string",
      "id": 1,
      "lastname": "Chen",
      "middle_name": "Ava Chen",
      "mobilephone": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "number": "string",
      "phone": "string",
      "postalcode": "string",
      "state": "string",
      "street": "string",
      "tags": "string",
      "updateHash": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `contact` | string |  |
| `country` | string |  |
| `created` | date |  |
| `custom` | object |  |
| `displayname` | string |  |
| `email` | string |  |
| `firstname` | string |  |
| `function` | string |  |
| `id` | number |  |
| `lastname` | string |  |
| `middle_name` | string |  |
| `mobilephone` | string |  |
| `modified` | date |  |
| `number` | string |  |
| `phone` | string |  |
| `postalcode` | string |  |
| `state` | string |  |
| `street` | string |  |
| `tags` | string |  |
| `updateHash` | string |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /contacts/:id/contactpersons` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contact-persons.md) for the provider-specific parameters and requirements.

