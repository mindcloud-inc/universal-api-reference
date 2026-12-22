# Go4Clients: Search Contacts

Finds contacts in Go4Clients by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Go4Clients `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchFilters": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/search-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchFilters": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchFilters` | string | yes | JSON array of filter objects with key, type, and value. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {
          "_id": "string",
          "createdOn": "2026-05-07T12:00:00.000Z",
          "height": "string",
          "lastUpdate": "2026-05-07T12:00:00.000Z",
          "Mobile Number": "string",
          "mobileNumber": "string",
          "name": "Ava Chen",
          "sex": "string",
          "source": "string",
          "weight": "string",
          "whiteLabelId": "string"
        }
      ],
      "first": true,
      "last": true,
      "number": 1,
      "numberOfElements": 1,
      "pageable": {
        "offset": 1,
        "paged": true,
        "pageNumber": 1,
        "pageSize": 1,
        "unpaged": true
      },
      "size": 1,
      "sort": {
        "sorted": true,
        "unsorted": true
      },
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content[]._id` | string |  |
| `content[].createdOn` | date |  |
| `content[].height` | string |  |
| `content[].lastUpdate` | date |  |
| `content[].Mobile Number` | string |  |
| `content[].mobileNumber` | string |  |
| `content[].name` | string |  |
| `content[].sex` | string |  |
| `content[].source` | string |  |
| `content[].weight` | string |  |
| `content[].whiteLabelId` | string |  |
| `first` | boolean |  |
| `last` | boolean |  |
| `number` | number |  |
| `numberOfElements` | number |  |
| `pageable.offset` | number |  |
| `pageable.paged` | boolean |  |
| `pageable.pageNumber` | number |  |
| `pageable.pageSize` | number |  |
| `pageable.unpaged` | boolean |  |
| `size` | number |  |
| `sort.sorted` | boolean |  |
| `sort.unsorted` | boolean |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Go4Clients API, this operation is `GET /api/groupscontacts/contacts/v1.0` (base URL `https://cloud.go4clients.com:8580`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

