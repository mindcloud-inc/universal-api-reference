# Confluence: List Tasks

Retrieves a list of tasks from Confluence.

```
POST https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Confluence `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cloudId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/list-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cloudId": "string"
    },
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
| `cloudId` | string | yes | Confluence site cloud ID. Run List Accessible Resources to find it. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Links": {
        "base": "https://example.com"
      },
      "results": [
        {
          "assignedTo": {},
          "body": {},
          "completedAt": {},
          "completedBy": {},
          "createdAt": "string",
          "createdBy": "string",
          "dueAt": {},
          "id": "string",
          "localId": "string",
          "pageId": "string",
          "spaceId": "string",
          "status": "string",
          "updatedAt": {}
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Links.base` | string |  |
| `results[].assignedTo` | object |  |
| `results[].body` | object |  |
| `results[].completedAt` | object |  |
| `results[].completedBy` | object |  |
| `results[].createdAt` | string |  |
| `results[].createdBy` | string |  |
| `results[].dueAt` | object |  |
| `results[].id` | string |  |
| `results[].localId` | string |  |
| `results[].pageId` | string |  |
| `results[].spaceId` | string |  |
| `results[].status` | string |  |
| `results[].updatedAt` | object |  |

## Native endpoint

Through the native Confluence API, this operation is `GET /ex/confluence/:cloudId/wiki/api/v2/tasks` (base URL `https://api.atlassian.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

