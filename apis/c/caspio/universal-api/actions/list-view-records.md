# Caspio: List View Records

Retrieves all view records from Caspio.

```
POST https://connect.mindcloud.co/v2/universal/apps/caspio/actions/list-view-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caspio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caspio/actions/list-view-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "viewName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caspio/actions/list-view-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "viewName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `viewName` | string | yes | Target view name. |
| `limit` | number | no | Maximum rows to return. |
| `pageNumber` | number | no | Page number. |
| `pageSize` | number | no | Rows per page. |
| `getPaginationInfo` | boolean | no | Set true to include pagination metadata. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated field list. |
| `where` | string | no | SQL-like WHERE clause. |
| `groupBy` | string | no | SQL-like GROUP BY clause. |
| `orderBy` | string | no | SQL-like ORDER BY clause. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Caspio API returns.

## Native endpoint

Through the native Caspio API, this operation is `GET /v3/views/{viewName}/records` (base URL `https://d2hbw900.caspio.com/integrations/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-view-records.md) for the provider-specific parameters and requirements.

