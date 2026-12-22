# Galileo: List Log Streams Paginated

Finds log streams for a Galileo project with pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/galileo/actions/list-log-streams-paginated/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Galileo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/galileo/actions/list-log-streams-paginated/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/galileo/actions/list-log-streams-paginated/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Galileo project UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "limit": 1,
      "logStreams": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "createdBy": "string",
          "createdByUser": {},
          "hasUserCreatedSessions": true,
          "id": "string",
          "name": "Ava Chen",
          "numSpans": 1,
          "numTraces": 1,
          "projectId": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ],
      "nextStartingToken": 1,
      "paginated": true,
      "startingToken": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `limit` | number |  |
| `logStreams` | array<object> |  |
| `logStreams[].createdAt` | date |  |
| `logStreams[].createdBy` | string |  |
| `logStreams[].createdByUser` | object |  |
| `logStreams[].hasUserCreatedSessions` | boolean |  |
| `logStreams[].id` | string |  |
| `logStreams[].name` | string |  |
| `logStreams[].numSpans` | number |  |
| `logStreams[].numTraces` | number |  |
| `logStreams[].projectId` | string |  |
| `logStreams[].updatedAt` | date |  |
| `nextStartingToken` | number |  |
| `paginated` | boolean |  |
| `startingToken` | number |  |

## Native endpoint

Through the native Galileo API, this operation is `GET /v2/projects/:project_id/log_streams/paginated` (base URL `https://api.galileo.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-log-streams-paginated.md) for the provider-specific parameters and requirements.

