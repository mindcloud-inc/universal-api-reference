# Apiframe: Upload and Prepare Training Images

Uploads and prepares AI photo training images in Apiframe.

```
POST https://connect.mindcloud.co/v2/universal/apps/apiframe/actions/upload-and-prepare-training-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apiframe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apiframe/actions/upload-and-prepare-training-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "images[]": [
      "string"
    ],
    "ethnicity": "string",
    "gender": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apiframe/actions/upload-and-prepare-training-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "images[]": ["string"],
      "ethnicity": "string",
      "gender": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `images[]` | array<string> | yes |  |
| `ethnicity` | string | yes |  |
| `gender` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "task_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `task_id` | string |  |

## Native endpoint

Through the native Apiframe API, this operation is `POST /ai-photo-upload` (base URL `https://api.apiframe.pro`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-and-prepare-training-images.md) for the provider-specific parameters and requirements.

