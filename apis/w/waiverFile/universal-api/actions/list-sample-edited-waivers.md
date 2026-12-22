# WaiverFile: List Sample Edited Waivers

Retrieves sample edited waivers from WaiverFile.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-sample-edited-waivers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-sample-edited-waivers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-sample-edited-waivers/run', {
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
      "_attachments": [
        {}
      ],
      "_images": [
        {}
      ],
      "_participants": [
        {}
      ],
      "_waiverEvent": {},
      "_waiverForm": {},
      "_WPObjectStatus": 1,
      "me": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_attachments` | array<object> |  |
| `_images` | array<object> |  |
| `_participants` | array<object> |  |
| `_waiverEvent` | object |  |
| `_waiverForm` | object |  |
| `_WPObjectStatus` | number |  |
| `me` | object |  |

## Native endpoint

Through the native WaiverFile API, this operation is `GET /sampledata/editwaiver` (base URL `https://api.waiverfile.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sample-edited-waivers.md) for the provider-specific parameters and requirements.

