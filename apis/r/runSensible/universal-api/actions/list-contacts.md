# RunSensible: List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RunSensible `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/list-contacts/run', {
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
| `expSearch` | string | no | Optional text search string. Example: `Jane Doe`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "communication_Email": "ava@example.com",
          "id": "string",
          "name": "Ava Chen"
        }
      ],
      "exception": {},
      "pageCount": 1,
      "pageNo": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].communication_Email` | string |  |
| `data[].id` | string |  |
| `data[].name` | string |  |
| `exception` | object |  |
| `pageCount` | number |  |
| `pageNo` | number |  |
| `total` | number |  |

## Native endpoint

Through the native RunSensible API, this operation is `GET /api/Person/GetAllPaged` (base URL `https://app.runsensible.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

