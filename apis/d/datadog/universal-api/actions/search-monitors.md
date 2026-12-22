# Datadog: Search Monitors

Finds monitors in Datadog by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/search-monitors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/search-monitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/search-monitors/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number to start monitor search pagination from. |
| `perPage` | number | no | Number of monitor search results to return per page. |
| `query` | string | no | Monitor search query from the Datadog Manage Monitors page URL, for example type:metric status:alert. |
| `sort` | string | no | Sort order in the form field,direction such as name,asc or status,desc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "counts": {},
      "metadata": {},
      "monitors": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `counts` | object |  |
| `metadata` | object |  |
| `monitors` | array<object> |  |

## Native endpoint

Through the native Datadog API, this operation is `GET /api/v1/monitor/search` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-monitors.md) for the provider-specific parameters and requirements.

