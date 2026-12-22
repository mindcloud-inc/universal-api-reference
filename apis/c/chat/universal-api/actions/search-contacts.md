# 2Chat: Search Contacts

Finds contacts in 2Chat by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/chat/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Chat `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chat/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chat/actions/search-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
| `query` | string | yes | Search text matched against contact fields. |
| `channelUuid` | string | no | Limit results to a specific WhatsApp channel UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        {
          "channelUuid": {},
          "details": [
            {
              "createdAt": "2026-05-07T12:00:00.000Z",
              "createdAtTimestamp": "2026-05-07T12:00:00.000Z",
              "type": "string",
              "value": "string"
            }
          ],
          "firstName": "Ava",
          "lastName": "Chen",
          "lastUpdated": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "profilePicUrl": {},
          "uuid": "string"
        }
      ],
      "count": 1,
      "page": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts[].channelUuid` | object |  |
| `contacts[].details[].createdAt` | date |  |
| `contacts[].details[].createdAtTimestamp` | date |  |
| `contacts[].details[].type` | string |  |
| `contacts[].details[].value` | string |  |
| `contacts[].firstName` | string |  |
| `contacts[].lastName` | string |  |
| `contacts[].lastUpdated` | date |  |
| `contacts[].name` | string |  |
| `contacts[].profilePicUrl` | object |  |
| `contacts[].uuid` | string |  |
| `count` | number |  |
| `page` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native 2Chat API, this operation is `GET /contacts/search` (base URL `https://api.p.2chat.io/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

