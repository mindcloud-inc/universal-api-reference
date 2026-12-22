# Stability AI: Generate Point Aware 3D Asset

Creates a point-aware 3D asset in Stability AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/generate-point-aware3-d-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stability AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/generate-point-aware3-d-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/generate-point-aware3-d-asset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `image` | file | yes | Source image file used to generate the point-aware 3D asset. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file` | string | Generated GLB 3D asset. |

## Native endpoint

Through the native Stability AI API, this operation is `POST /v2beta/3d/stable-point-aware-3d` (base URL `https://api.stability.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-point-aware3-d-asset.md) for the provider-specific parameters and requirements.

