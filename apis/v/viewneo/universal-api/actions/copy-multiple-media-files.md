# Viewneo: Copy Multiple Media Files

Copies multiple media files in Viewneo.

```
POST https://connect.mindcloud.co/v2/universal/apps/viewneo/actions/copy-multiple-media-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewneo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewneo/actions/copy-multiple-media-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targetId": 1,
    "mediaFileIds[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewneo/actions/copy-multiple-media-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targetId": 1,
      "mediaFileIds[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `targetId` | number | yes |  |
| `mediaFileIds[]` | array<number> | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewneo API returns.

## Native endpoint

Through the native Viewneo API, this operation is `POST /mediafile/copy/:targetId` (base URL `https://cloud.viewneo.com/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/copy-multiple-media-files.md) for the provider-specific parameters and requirements.

