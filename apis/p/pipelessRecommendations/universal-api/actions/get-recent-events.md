# Pipeless Recommendations: Get Recent Events

Retrieves recent events from Pipeless Recommendations.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recent-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipeless Recommendations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recent-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recent-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Numeric Pipeless app ID for the target recommendation app. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event": {
        "endObject": {
          "createdOn": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "modifiedOn": "2026-05-07T12:00:00.000Z",
          "type": "string"
        },
        "relationship": {
          "createdOn": "2026-05-07T12:00:00.000Z",
          "type": "string"
        },
        "startObject": {
          "createdOn": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "modifiedOn": "2026-05-07T12:00:00.000Z",
          "type": "string"
        }
      },
      "eventAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event.endObject.createdOn` | date |  |
| `event.endObject.id` | string |  |
| `event.endObject.modifiedOn` | date |  |
| `event.endObject.type` | string |  |
| `event.relationship.createdOn` | date |  |
| `event.relationship.type` | string |  |
| `event.startObject.createdOn` | date |  |
| `event.startObject.id` | string |  |
| `event.startObject.modifiedOn` | date |  |
| `event.startObject.type` | string |  |
| `eventAt` | date | When the event occurred. |

## Native endpoint

Through the native Pipeless Recommendations API, this operation is `GET /v1/apps/:appId/recent-events` (base URL `https://api.pipeless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recent-events.md) for the provider-specific parameters and requirements.

