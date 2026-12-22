# Apify: Get Actor Task

Retrieves an actor task from Apify.

```
POST https://connect.mindcloud.co/v2/universal/apps/apify/actions/get-actor-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apify/actions/get-actor-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "actorTaskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apify/actions/get-actor-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "actorTaskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `actorTaskId` | string | yes | The ID of the actor task to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "actId": "string",
        "createdAt": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "input": {
          "message": "string"
        },
        "modifiedAt": "2026-05-07T12:00:00.000Z",
        "name": "Ava Chen",
        "options": {},
        "standbyUrl": {},
        "stats": {
          "lastRunStartedAt": "2026-05-07T12:00:00.000Z",
          "totalRuns": 1
        },
        "title": "string",
        "userId": "string",
        "username": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.actId` | string |  |
| `data.createdAt` | date |  |
| `data.id` | string |  |
| `data.input.message` | string |  |
| `data.modifiedAt` | date |  |
| `data.name` | string |  |
| `data.options` | object |  |
| `data.standbyUrl` | object |  |
| `data.stats.lastRunStartedAt` | date |  |
| `data.stats.totalRuns` | number |  |
| `data.title` | string |  |
| `data.userId` | string |  |
| `data.username` | string |  |

## Native endpoint

Through the native Apify API, this operation is `GET /v2/actor-tasks/:actorTaskId` (base URL `https://api.apify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-actor-task.md) for the provider-specific parameters and requirements.

