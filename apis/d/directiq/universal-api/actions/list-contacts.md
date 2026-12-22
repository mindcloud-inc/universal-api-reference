# DirectIQ: List Contacts

Retrieves a paginated list of contacts from DirectIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-contacts/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "clientId": 1,
      "createdDate": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "keys": [
        [
          {}
        ]
      ],
      "lastName": "Chen",
      "lists": [
        [
          {}
        ]
      ],
      "notes": [
        [
          {}
        ]
      ],
      "quality": 1,
      "reactivationRequests": [
        [
          {}
        ]
      ],
      "status": "string",
      "statusDate": "2026-05-07T12:00:00.000Z",
      "tags": [
        [
          {}
        ]
      ],
      "updatedDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientId` | number |  |
| `createdDate` | date |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `keys[]` | array<object> |  |
| `keys[].dateFormat` | string |  |
| `keys[].dateValue` | date |  |
| `keys[].id` | number |  |
| `keys[].keyType` | number |  |
| `keys[].name` | string |  |
| `keys[].numberValue` | number |  |
| `keys[].shortCode` | string |  |
| `keys[].value` | string |  |
| `lastName` | string |  |
| `lists[]` | array<object> |  |
| `lists[].id` | number |  |
| `lists[].name` | string |  |
| `notes[]` | array<object> |  |
| `notes[].createdDate` | date |  |
| `notes[].id` | number |  |
| `notes[].note` | string |  |
| `quality` | number |  |
| `reactivationRequests[]` | array<object> |  |
| `status` | string |  |
| `statusDate` | date |  |
| `tags[]` | array<object> |  |
| `tags[].id` | number |  |
| `tags[].name` | string |  |
| `updatedDate` | date |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /contacts/contact/list` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

