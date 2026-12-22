# Spoki: List Contacts

Lists and searches contacts for the authenticated account.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoki `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-contacts/run', {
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
      "chatLink": "https://example.com",
      "contactfieldSet": [
        {}
      ],
      "contactfieldValues": {},
      "createdDatetime": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "hasInvalidPhone": true,
      "id": 1,
      "isBlocked": true,
      "isRestricted": true,
      "language": "string",
      "lastName": "Chen",
      "listSet": [
        {}
      ],
      "phone": "string",
      "roleSet": [
        {}
      ],
      "status": "string",
      "tagSet": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatLink` | string |  |
| `contactfieldSet` | array<object> |  |
| `contactfieldValues` | object |  |
| `createdDatetime` | date |  |
| `email` | string |  |
| `firstName` | string |  |
| `hasInvalidPhone` | boolean |  |
| `id` | number |  |
| `isBlocked` | boolean |  |
| `isRestricted` | boolean |  |
| `language` | string |  |
| `lastName` | string |  |
| `listSet` | array<object> |  |
| `phone` | string |  |
| `roleSet` | array<object> |  |
| `status` | string |  |
| `tagSet` | array<object> |  |

## Native endpoint

Through the native Spoki API, this operation is `GET /contacts/` (base URL `https://api.spoki.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

