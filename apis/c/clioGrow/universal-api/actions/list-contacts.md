# Clio Grow: List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/clioGrow/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clio Grow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clioGrow/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clioGrow/actions/list-contacts/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Search across contact names, emails, and phone numbers. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdSince` | date | no | Only include contacts created on or after this ISO-8601 timestamp. |
| `updatedSince` | date | no | Only include contacts updated on or after this ISO-8601 timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clioId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "emails": [
        "ava@example.com"
      ],
      "firstName": "Ava",
      "globalId": "string",
      "id": 1,
      "lastName": "Chen",
      "name": "Ava Chen",
      "phoneNumbers": [
        "string"
      ],
      "status": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clioId` | number |  |
| `createdAt` | date |  |
| `emails` | array<string> |  |
| `firstName` | string |  |
| `globalId` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `name` | string |  |
| `phoneNumbers` | array<string> |  |
| `status` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Clio Grow API, this operation is `GET /contacts` (base URL `https://api.clio.com/grow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

