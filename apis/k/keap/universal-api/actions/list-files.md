# Keap: List Files



```
POST https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Keap `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-files/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-files/run', {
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
      "category": "string",
      "contactId": "string",
      "createdById": "string",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "fileBoxType": "string",
      "fileSize": 1,
      "id": "string",
      "isPublic": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `contactId` | string |  |
| `createdById` | string |  |
| `createdTime` | date |  |
| `fileBoxType` | string |  |
| `fileSize` | number |  |
| `id` | string |  |
| `isPublic` | boolean |  |

## Native endpoint

Through the native Keap API, this operation is `GET /files` (base URL `https://api.infusionsoft.com/crm/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-files.md) for the provider-specific parameters and requirements.

