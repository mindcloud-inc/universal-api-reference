# Instructure: Get Page Views Query Status

Retrieves page views query status from Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-page-views-query-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-page-views-query-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-page-views-query-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queryId` | string | yes | Page views query ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "poll_url": "https://example.com",
      "query_id": "string",
      "results_url": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `poll_url` | string |  |
| `query_id` | string |  |
| `results_url` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Instructure API, this operation is `GET /users/self/page_views/query/:query_id` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-views-query-status.md) for the provider-specific parameters and requirements.

