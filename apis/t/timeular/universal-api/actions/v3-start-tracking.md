# Timeular: V3 Start Tracking

Creates a tracking session in the Timeular v3 API.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v3-start-tracking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v3-start-tracking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v3-start-tracking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes |  |
| `startedAt` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentTracking": {
        "activityId": "string",
        "id": 1,
        "note": {
          "mentions": [
            {
              "id": 1,
              "key": "string",
              "label": "string",
              "scope": "string",
              "spaceId": "string"
            }
          ],
          "tags": [
            {
              "id": 1,
              "key": "string",
              "label": "string",
              "scope": "string",
              "spaceId": "string"
            }
          ],
          "text": "string"
        },
        "startedAt": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentTracking.activityId` | string |  |
| `currentTracking.id` | number |  |
| `currentTracking.note.mentions[].id` | number |  |
| `currentTracking.note.mentions[].key` | string |  |
| `currentTracking.note.mentions[].label` | string |  |
| `currentTracking.note.mentions[].scope` | string |  |
| `currentTracking.note.mentions[].spaceId` | string |  |
| `currentTracking.note.tags[].id` | number |  |
| `currentTracking.note.tags[].key` | string |  |
| `currentTracking.note.tags[].label` | string |  |
| `currentTracking.note.tags[].scope` | string |  |
| `currentTracking.note.tags[].spaceId` | string |  |
| `currentTracking.note.text` | string |  |
| `currentTracking.startedAt` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `POST /api/v3/tracking/:activityId/start` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/v3-start-tracking.md) for the provider-specific parameters and requirements.

