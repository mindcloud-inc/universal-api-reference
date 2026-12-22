# Benchmark Email: List Contact Segments

Retrieves contact segments from Benchmark Email.

```
POST https://connect.mindcloud.co/v2/universal/apps/benchmarkEmail/actions/list-contact-segments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Benchmark Email `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/benchmarkEmail/actions/list-contact-segments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filter": "string",
    "orderBy": "Name",
    "pageSize": "100",
    "sortOrder": "ASC"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/benchmarkEmail/actions/list-contact-segments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filter": "string",
      "orderBy": "Name",
      "pageSize": "100",
      "sortOrder": "ASC"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | yes | Optional segment name filter. |
| `orderBy` | string | yes | Segment sort column. Default: `Name`. |
| `pageNumber` | string | no | Optional page number for segment results. Default: `1`. |
| `pageSize` | string | yes | Number of segment rows to return. Default: `100`. |
| `sortOrder` | string | yes | Segment sort direction. Default: `ASC`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Benchmark Email API returns.

## Native endpoint

Through the native Benchmark Email API, this operation is `GET /Contact/Segments` (base URL `https://clientapi.benchmarkemail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-segments.md) for the provider-specific parameters and requirements.

