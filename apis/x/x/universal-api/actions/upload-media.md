# X: Upload Media



```
POST https://connect.mindcloud.co/v2/universal/apps/x/actions/upload-media/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/x/actions/upload-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "media": "string",
    "mediaCategory": "dm_gif"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/x/actions/upload-media/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "media": "string",
      "mediaCategory": "dm_gif"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `media` | string | yes | Base64-encoded file contents for the JSON upload request. |
| `mediaCategory` | list<string> | yes | One of: `dm_gif`, `dm_image`, `dm_video`, `subtitles`, `tweet_gif`, `tweet_image`, `tweet_video`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `additionalOwners` | string | no | User IDs that can use this media, sent as a comma-separated list. Accepts multiple values in one string, delimited by `,`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native X API returns.

## Native endpoint

Through the native X API, this operation is `POST /2/media/upload` (base URL `https://api.x.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-media.md) for the provider-specific parameters and requirements.

