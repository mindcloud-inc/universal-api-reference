# Leadspicker: List Project Timeline Events

Retrieves timeline events for a project in Leadspicker.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-project-timeline-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadspicker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-project-timeline-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-project-timeline-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Leadspicker project identifier. |
| `page` | number | no | Page number for timeline events. Default: `1`. |
| `pageSize` | number | no | Number of timeline events per page. Default: `50`. |
| `search` | string | no | Search project timeline events. |
| `eventTypes` | string<string> | no | Comma-separated event types to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "page": 1,
      "page_size": 1,
      "results": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `page` | number |  |
| `page_size` | number |  |
| `results` | array<object> |  |
| `total` | number |  |

## Native endpoint

Through the native Leadspicker API, this operation is `GET /app/sb/api/projects/:project_id/events` (base URL `https://app.leadspicker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-timeline-events.md) for the provider-specific parameters and requirements.

