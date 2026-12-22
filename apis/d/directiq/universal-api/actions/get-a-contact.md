# DirectIQ: Get a contact

Retrieves a contact from DirectIQ by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-contact/run', {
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
| `reactivationRequests[].active` | boolean |  |
| `reactivationRequests[].completedDate` | date |  |
| `reactivationRequests[].createdDate` | date |  |
| `reactivationRequests[].hashId` | string |  |
| `reactivationRequests[].language` | string |  |
| `reactivationRequests[].s3Key` | string |  |
| `status` | string |  |
| `statusDate` | date |  |
| `tags[]` | array<object> |  |
| `tags[].id` | number |  |
| `tags[].name` | string |  |
| `updatedDate` | date |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /contacts/contact/get/{id}` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-contact.md) for the provider-specific parameters and requirements.

