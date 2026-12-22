# Tableau Cloud: Query Workbooks for User

Retrieves a user's workbooks from Tableau Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/query-workbooks-for-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tableau Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/query-workbooks-for-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/query-workbooks-for-user/run', {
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
      "contentUrl": "https://example.com",
      "createdAt": "string",
      "defaultViewId": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "showTabs": "string",
      "size": "string",
      "updatedAt": "string",
      "webpageUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentUrl` | string | Workbook content URL. |
| `createdAt` | string | Creation timestamp. |
| `defaultViewId` | string | Default view ID. |
| `description` | string | Workbook description. |
| `id` | string | Workbook ID. |
| `name` | string | Workbook name. |
| `showTabs` | string | Whether workbook tabs are shown. |
| `size` | string | Workbook size. |
| `updatedAt` | string | Last update timestamp. |
| `webpageUrl` | string | Workbook web URL. |

## Native endpoint

Through the native Tableau Cloud API, this operation is `GET /sites/site-id/users/user-id/workbooks` (base URL `https://us-east-1.online.tableau.com/api/3.28`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/query-workbooks-for-user.md) for the provider-specific parameters and requirements.

