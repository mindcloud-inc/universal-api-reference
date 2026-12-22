# PiAPI/Wanx: Create Image to Video with Keyframes

Creates a keyframed image-to-video task in PiAPI/Wanx.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-keyframe/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Wanx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-keyframe/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input.start_image": "https://i.ibb.co/wbw9GLY/girl.webp",
    "input.end_image": "https://i.ibb.co/wbw9GLY/girl.webp"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-keyframe/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input.start_image": "https://i.ibb.co/wbw9GLY/girl.webp",
      "input.end_image": "https://i.ibb.co/wbw9GLY/girl.webp"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input.prompt` | string | no | Describe the video you want WanX to generate. Example: `A cinematic scene with natural motion and consistent detail`. |
| `input.aspect_ratio` | string | no | Supported ratios are 16:9 and 9:16. PiAPI defaults to 16:9. Default: `16:9`. Example: `16:9`. |
| `input.start_image` | string | yes | Image URL or base64 image data for the starting frame. Example: `https://i.ibb.co/wbw9GLY/girl.webp`. |
| `input.end_image` | string | yes | Image URL or base64 image data for the ending frame. Example: `https://i.ibb.co/wbw9GLY/girl.webp`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input.negative_prompt` | string | no | Describe elements you want the model to avoid. Example: `blurry, flicker, low detail`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PiAPI/Wanx API returns.

## Native endpoint

Through the native PiAPI/Wanx API, this operation is `POST /api/v1/task` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-image-to-video-keyframe.md) for the provider-specific parameters and requirements.

