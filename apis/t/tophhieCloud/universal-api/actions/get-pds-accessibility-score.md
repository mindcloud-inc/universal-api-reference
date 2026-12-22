# Tophhie Cloud: Get PDS Accessibility Score



```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-pds-accessibility-score/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-pds-accessibility-score/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "did": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-pds-accessibility-score/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "did": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `did` | string | yes | The decentralized identifier for the PDS repository. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "altCoveragePct": 1,
      "imagePosts": 1,
      "imagesWithAlt": 1,
      "postCoveragePct": 1,
      "postsWithAllImagesAlt": 1,
      "score": 1,
      "totalImages": 1,
      "totalPosts": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `altCoveragePct` | number | Image alt text coverage percentage. |
| `imagePosts` | number | Posts with images. |
| `imagesWithAlt` | number | Images with alt text. |
| `postCoveragePct` | number | Post coverage percentage. |
| `postsWithAllImagesAlt` | number | Posts where all images have alt text. |
| `score` | number | Accessibility score. |
| `totalImages` | number | Total images analyzed. |
| `totalPosts` | number | Total posts analyzed. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /pds/accessibilityScore/{did}` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pds-accessibility-score.md) for the provider-specific parameters and requirements.

