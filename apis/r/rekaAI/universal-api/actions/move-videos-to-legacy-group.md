# Reka AI: Move Videos To Legacy Group

Updates legacy video group membership in Reka AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/rekaAI/actions/move-videos-to-legacy-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reka AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rekaAI/actions/move-videos-to-legacy-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "video_ids": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rekaAI/actions/move-videos-to-legacy-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "video_ids": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `video_ids` | string | yes | Video IDs to move |

## Response

```json
{
  "success": true,
  "data": [
    {
      "groupId": "string",
      "movedCount": 1,
      "status": "string",
      "videoIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groupId` | string | Destination group identifier |
| `movedCount` | number | Number of videos moved |
| `status` | string | Status of the move operation |
| `videoIds` | array<string> | Video IDs that were moved |

## Native endpoint

Through the native Reka AI API, this operation is `POST https://vision-agent.api.reka.ai/v1/videos/group` (base URL `https://api.reka.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-videos-to-legacy-group.md) for the provider-specific parameters and requirements.

