# PiAPI/Wanx: Create Image to Video with LoRA

Creates a LoRA image-to-video task in PiAPI/Wanx.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video14b-lora/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Wanx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video14b-lora/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input.prompt": "A cinematic scene with natural motion and consistent detail",
    "input.image": "https://i.ibb.co/wbw9GLY/girl.webp",
    "input.lora_settings[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video14b-lora/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input.prompt": "A cinematic scene with natural motion and consistent detail",
      "input.image": "https://i.ibb.co/wbw9GLY/girl.webp",
      "input.lora_settings[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input.prompt` | string | yes | Describe the video you want WanX to generate. Example: `A cinematic scene with natural motion and consistent detail`. |
| `input.image` | string | yes | Image URL or base64 image data for WanX image-to-video generation. Example: `https://i.ibb.co/wbw9GLY/girl.webp`. |
| `input.aspect_ratio` | string | no | Supported ratios are 16:9 and 9:16. PiAPI defaults to 16:9. Default: `16:9`. Example: `16:9`. |
| `input.lora_settings[]` | array<object> | yes | Array of LoRA objects such as [{"lora_type":"ghibli","lora_strength":1.0}]. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input.negative_prompt` | string | no | Describe elements you want the model to avoid. Example: `blurry, flicker, low detail`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PiAPI/Wanx API returns.

## Native endpoint

Through the native PiAPI/Wanx API, this operation is `POST /api/v1/task` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-image-to-video14b-lora.md) for the provider-specific parameters and requirements.

