# Gridfox: Search User Groups

Finds user groups in a Gridfox project.

```
POST https://connect.mindcloud.co/v2/universal/apps/gridfox/actions/search-user-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gridfox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gridfox/actions/search-user-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gridfox/actions/search-user-groups/run', {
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
      "data": [
        {}
      ],
      "pageNumber": 1,
      "pageSize": 1,
      "totalPages": 1,
      "totalRecords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | User groups returned by the project search. |
| `pageNumber` | number | Current page number. |
| `pageSize` | number | Page size used by the response. |
| `totalPages` | number | Total number of pages. |
| `totalRecords` | number | Total number of matching groups. |

## Native endpoint

Through the native Gridfox API, this operation is `GET /groups` (base URL `https://api.gridfox.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-user-groups.md) for the provider-specific parameters and requirements.

