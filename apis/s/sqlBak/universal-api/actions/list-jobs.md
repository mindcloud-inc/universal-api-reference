# SqlBak: List Jobs

Retrieves jobs from SqlBak.

```
POST https://connect.mindcloud.co/v2/universal/apps/sqlBak/actions/list-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SqlBak `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sqlBak/actions/list-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sqlBak/actions/list-jobs/run', {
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
| `name` | string | no | Filter jobs whose name contains this substring. |
| `jobType` | list | no | Filter jobs by job type. One of: `backup`, `maintenance`. |
| `serverId` | number | no | Filter jobs by server ID. |
| `dbmsConnectionId` | number | no | Filter jobs by DBMS connection ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "has_more": true,
      "list": [
        {}
      ],
      "page": 1,
      "page_size": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_more` | boolean | Whether another page can be requested. |
| `list` | array<object> | Jobs returned for the current page. |
| `page` | number | Current page number. |
| `page_size` | number | Requested page size. |
| `total` | number | Total matching records. |

## Native endpoint

Through the native SqlBak API, this operation is `GET /jobs` (base URL `https://sqlbak.com/public-api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-jobs.md) for the provider-specific parameters and requirements.

