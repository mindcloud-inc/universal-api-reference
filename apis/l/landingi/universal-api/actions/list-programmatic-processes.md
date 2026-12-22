# Landingi: List Programmatic Processes

Retrieves programmatic landing page processes from Landingi.

```
POST https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-programmatic-processes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Landingi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-programmatic-processes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-programmatic-processes/run', {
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
| `filters` | object | no |  |
| `filters.query` | string | no | Search by process name. |
| `filters.sourceUuid` | string | no | Filter by the source landing page UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "errors": 1,
      "identifier": "string",
      "name": "Ava Chen",
      "processed": 1,
      "source_archived": true,
      "source_uuid": "string",
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string | Process creation timestamp. |
| `errors` | number | Number of landing pages that failed. |
| `identifier` | string | Programmatic process identifier. |
| `name` | string | Programmatic process name. |
| `processed` | number | Number of processed landing pages. |
| `source_archived` | boolean | Whether the source landing page is archived. |
| `source_uuid` | string | Source landing page UUID. |
| `status` | string | Current process status. |
| `total` | number | Total landing pages in the process. |

## Native endpoint

Through the native Landingi API, this operation is `GET /landing-page/programmatic/processes` (base URL `https://api.landingi.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-programmatic-processes.md) for the provider-specific parameters and requirements.

