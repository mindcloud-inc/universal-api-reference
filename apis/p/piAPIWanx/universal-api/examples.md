# PiAPI/Wanx Universal API Examples

These examples use the MindCloud API key and PiAPI/Wanx connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Info

Retrieves account info from PiAPI/Wanx.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/get-account-info/run', {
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

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Get Account Info action reference](actions/get-account-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/piAPIWanx/latest/actions/get-account-info).

## Create Image to Video with Camera Control

Creates a camera-controlled video task in PiAPI/Wanx.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-control-camera/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input.image": "https://i.ibb.co/wbw9GLY/girl.webp",
    "input.control_camera_settings[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/create-image-to-video-control-camera/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input.image": "https://i.ibb.co/wbw9GLY/girl.webp",
      "input.control_camera_settings[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Create Image to Video with Camera Control action reference](actions/create-image-to-video-control-camera.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/piAPIWanx/latest/actions/create-image-to-video-control-camera).
