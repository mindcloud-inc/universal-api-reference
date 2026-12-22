# Pipeless Recommendations: Get Activity Feed

Retrieves an activity feed for an object in Pipeless Recommendations.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-activity-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipeless Recommendations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-activity-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "1885",
    "object.id": "33",
    "object.type": "user"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-activity-feed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "1885",
      "object.id": "33",
      "object.type": "user"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Numeric Pipeless app ID. Default: `1885`. |
| `object.id` | string | yes | Default: `33`. |
| `object.type` | string | yes | Default: `user`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "events": [
        {
          "actionObject": {
            "createdOn": "2026-05-07T12:00:00.000Z",
            "id": "string",
            "modifiedOn": "2026-05-07T12:00:00.000Z",
            "type": "string"
          },
          "actionRelationship": {
            "createdOn": "2026-05-07T12:00:00.000Z",
            "type": "string"
          },
          "actorObject": {
            "createdOn": "2026-05-07T12:00:00.000Z",
            "id": "string",
            "modifiedOn": "2026-05-07T12:00:00.000Z",
            "type": "string"
          }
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
| `events[].actionObject.createdOn` | date |  |
| `events[].actionObject.id` | string |  |
| `events[].actionObject.modifiedOn` | date |  |
| `events[].actionObject.type` | string |  |
| `events[].actionRelationship.createdOn` | date |  |
| `events[].actionRelationship.type` | string |  |
| `events[].actorObject.createdOn` | date |  |
| `events[].actorObject.id` | string |  |
| `events[].actorObject.modifiedOn` | date |  |
| `events[].actorObject.type` | string |  |

## Native endpoint

Through the native Pipeless Recommendations API, this operation is `GET /v1/apps/:appId/algos/activity/feed` (base URL `https://api.pipeless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-activity-feed.md) for the provider-specific parameters and requirements.

