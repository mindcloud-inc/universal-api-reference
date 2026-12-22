# PiAPI/Wanx: Create Image to Video with Camera Control

Creates a camera-controlled video task in PiAPI/Wanx.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-control-camera/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Wanx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-control-camera/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input.image": "https://i.ibb.co/wbw9GLY/girl.webp",
    "input.control_camera_settings[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-control-camera/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input.image": "https://i.ibb.co/wbw9GLY/girl.webp",
      "input.control_camera_settings[]": [{}]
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
| `input.image` | string | yes | Image URL or base64 image data for WanX image-to-video generation. Example: `https://i.ibb.co/wbw9GLY/girl.webp`. |
| `input.control_camera_settings[]` | array<object> | yes | Array of camera control objects such as [{"type":"static","config":{"horizontal":0,"vertical":0,"pan":0,"tilt":0,"roll":0,"zoom":0}}]. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input.negative_prompt` | string | no | Describe elements you want the model to avoid. Example: `blurry, flicker, low detail`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PiAPI/Wanx API returns.

## Native endpoint

Through the native PiAPI/Wanx API, this operation is `POST /api/v1/task` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-image-to-video-control-camera.md) for the provider-specific parameters and requirements.

