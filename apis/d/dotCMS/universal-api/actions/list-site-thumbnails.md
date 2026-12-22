# DotCMS: List Site Thumbnails

Retrieves site thumbnail data from DotCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/list-site-thumbnails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DotCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/list-site-thumbnails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/list-site-thumbnails/run', {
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
      "entity": [
        {
          "hasThumbnail": true,
          "hostId": "string",
          "hostInode": "string",
          "hostName": "Ava Chen",
          "tagStorage": "string"
        }
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entity[].hasThumbnail` | boolean |  |
| `entity[].hostId` | string |  |
| `entity[].hostInode` | string |  |
| `entity[].hostName` | string |  |
| `entity[].tagStorage` | string |  |
| `pagination` | object |  |

## Native endpoint

Through the native DotCMS API, this operation is `GET /api/v1/site/thumbnails` (base URL `https://demo.dotcms.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-site-thumbnails.md) for the provider-specific parameters and requirements.

