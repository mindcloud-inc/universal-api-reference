# PiAPI/FaceSwap: List Active Tasks

Retrieves active task counts from PiAPI/FaceSwap.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIFaceSwap/actions/list-active-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/FaceSwap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIFaceSwap/actions/list-active-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIFaceSwap/actions/list-active-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "flux": {},
        "kling": {},
        "luma": {},
        "midjourney": {},
        "music-s": {},
        "music-u": {}
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | PiAPI response code. |
| `data` | object | Active task counts grouped by provider family. |
| `data.flux` | object | Active Flux task counters. |
| `data.kling` | object | Active Kling task counters. |
| `data.luma` | object | Active Luma task counters. |
| `data.midjourney` | object | Active Midjourney task counters. |
| `data.music-s` | object | Active music-s task counters. |
| `data.music-u` | object | Active music-u task counters. |
| `message` | string | PiAPI response message. |

## Native endpoint

Through the native PiAPI/FaceSwap API, this operation is `GET /account/active_tasks` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-tasks.md) for the provider-specific parameters and requirements.

