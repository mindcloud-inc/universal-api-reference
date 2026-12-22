# Apify: List Actor Task Runs

Retrieves runs for an Apify actor task.

```
POST https://connect.mindcloud.co/v2/universal/apps/apify/actions/list-actor-task-runs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apify/actions/list-actor-task-runs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apify/actions/list-actor-task-runs/run', {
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
| `actorTaskId` | string | yes | The ID of the actor task whose runs to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actId": "string",
      "actorTaskId": "string",
      "buildId": "string",
      "buildNumber": "string",
      "buildNumberInt": 1,
      "defaultDatasetId": "string",
      "defaultKeyValueStoreId": "string",
      "defaultRequestQueueId": "string",
      "finishedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "meta": {
        "origin": "string"
      },
      "startedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "usageTotalUsd": 1,
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actId` | string |  |
| `actorTaskId` | string |  |
| `buildId` | string |  |
| `buildNumber` | string |  |
| `buildNumberInt` | number |  |
| `defaultDatasetId` | string |  |
| `defaultKeyValueStoreId` | string |  |
| `defaultRequestQueueId` | string |  |
| `finishedAt` | date |  |
| `id` | string |  |
| `meta.origin` | string |  |
| `startedAt` | date |  |
| `status` | string |  |
| `usageTotalUsd` | number |  |
| `userId` | string |  |

## Native endpoint

Through the native Apify API, this operation is `GET /v2/actor-tasks/:actorTaskId/runs` (base URL `https://api.apify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-actor-task-runs.md) for the provider-specific parameters and requirements.

