# Refiner: List Contacts

Retrieves contacts from your Refiner account.

```
POST https://connect.mindcloud.co/v2/universal/apps/refiner/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Refiner `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refiner/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/refiner/actions/list-contacts/run', {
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
| `search` | string | no | Search contact email, ID, or name. |
| `formUuid` | string | no | Only include contacts linked to a specific survey. |
| `segmentUuid` | string | no | Only include contacts matching a specific segment. |
| `orderBy` | string | no | Sort contacts by first_seen_at, last_seen_at, or last_form_submission_at. |
| `pageCursor` | string | no | Cursor for the next contacts page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {},
      "attributes": {},
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "firstSeenAt": "2026-05-07T12:00:00.000Z",
      "lastSeenAt": "2026-05-07T12:00:00.000Z",
      "remoteId": "string",
      "segments": [
        {}
      ],
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | object |  |
| `attributes` | object |  |
| `displayName` | string |  |
| `email` | string |  |
| `firstSeenAt` | date |  |
| `lastSeenAt` | date |  |
| `remoteId` | string |  |
| `segments` | array<object> |  |
| `uuid` | string |  |

## Native endpoint

Through the native Refiner API, this operation is `GET /contacts` (base URL `https://api.refiner.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

