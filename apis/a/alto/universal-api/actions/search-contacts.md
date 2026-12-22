# Alto: Search Contacts

Finds contacts in Alto by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/search-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/search-contacts/run', {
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
| `contactType` | string | no | Contact type filter. |
| `query` | string | yes | Search text for contacts. |
| `archived` | boolean | no | Whether to search archived contacts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "category": "string",
      "contactId": "string",
      "displayName": "Ava Chen",
      "id": "string",
      "modifiedDate": "2026-05-07T12:00:00.000Z",
      "registeredOn": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `category` | string |  |
| `contactId` | string |  |
| `displayName` | string |  |
| `id` | string |  |
| `modifiedDate` | date |  |
| `registeredOn` | date |  |

## Native endpoint

Through the native Alto API, this operation is `GET /contacts/search` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

