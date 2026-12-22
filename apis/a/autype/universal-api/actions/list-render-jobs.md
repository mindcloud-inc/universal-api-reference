# Autype: List Render Jobs

Retrieves render jobs from Autype.

```
POST https://connect.mindcloud.co/v2/universal/apps/autype/actions/list-render-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autype `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autype/actions/list-render-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autype/actions/list-render-jobs/run', {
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
| `status` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "jobs": [
        {
          "completedAt": "2026-05-07T12:00:00.000Z",
          "createdAt": "2026-05-07T12:00:00.000Z",
          "downloadUrl": "https://example.com",
          "error": "string",
          "filename": "Ava Chen",
          "format": "string",
          "jobId": "string",
          "progress": 1,
          "status": "string"
        }
      ],
      "limit": 1,
      "page": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasMore` | boolean |  |
| `jobs[].completedAt` | date |  |
| `jobs[].createdAt` | date |  |
| `jobs[].downloadUrl` | string |  |
| `jobs[].error` | string |  |
| `jobs[].filename` | string |  |
| `jobs[].format` | string |  |
| `jobs[].jobId` | string |  |
| `jobs[].progress` | number |  |
| `jobs[].status` | string |  |
| `limit` | number |  |
| `page` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Autype API, this operation is `GET /render` (base URL `https://api.autype.com/api/v1/dev`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-render-jobs.md) for the provider-specific parameters and requirements.

