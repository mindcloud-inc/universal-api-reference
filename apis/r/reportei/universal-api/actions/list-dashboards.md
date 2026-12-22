# Reportei: List Dashboards

Retrieves dashboards from Reportei.

```
POST https://connect.mindcloud.co/v2/universal/apps/reportei/actions/list-dashboards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reportei `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reportei/actions/list-dashboards/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reportei/actions/list-dashboards/run', {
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
| `projectId` | number | no | Filtrar por projeto específico. |
| `createdAt` | date | no | Filtrar por data de criação. |
| `updatedAt` | date | no | Filtrar por data de atualização. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "external_url": "https://example.com",
          "id": 1,
          "subtitle": "string",
          "title": "string"
        }
      ],
      "meta": {
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].external_url` | string | Public dashboard URL |
| `data[].id` | number | Dashboard identifier |
| `data[].subtitle` | string | Dashboard subtitle |
| `data[].title` | string | Dashboard title |
| `meta.total` | number | Total number of dashboards |

## Native endpoint

Through the native Reportei API, this operation is `GET /dashboards` (base URL `https://app.reportei.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-dashboards.md) for the provider-specific parameters and requirements.

