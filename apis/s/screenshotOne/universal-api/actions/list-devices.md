# ScreenshotOne: List Devices



```
POST https://connect.mindcloud.co/v2/universal/apps/screenshotOne/actions/list-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScreenshotOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenshotOne/actions/list-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/screenshotOne/actions/list-devices/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "userAgent": "string",
      "viewport": {
        "deviceScaleFactor": 1,
        "hasTouch": true,
        "height": 1,
        "isLandscape": true,
        "isMobile": true,
        "width": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `name` | string |  |
| `userAgent` | string |  |
| `viewport.deviceScaleFactor` | number |  |
| `viewport.hasTouch` | boolean |  |
| `viewport.height` | number |  |
| `viewport.isLandscape` | boolean |  |
| `viewport.isMobile` | boolean |  |
| `viewport.width` | number |  |

## Native endpoint

Through the native ScreenshotOne API, this operation is `GET /devices` (base URL `https://api.screenshotone.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-devices.md) for the provider-specific parameters and requirements.

