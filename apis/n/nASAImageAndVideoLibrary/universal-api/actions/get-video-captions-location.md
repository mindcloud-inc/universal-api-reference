# NASA Image and Video Library: Get Video Captions Location

Retrieves a video captions URL from NASA Image and Video Library.

```
POST https://connect.mindcloud.co/v2/universal/apps/nASAImageAndVideoLibrary/actions/get-video-captions-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NASA Image and Video Library `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nASAImageAndVideoLibrary/actions/get-video-captions-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nasaId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nASAImageAndVideoLibrary/actions/get-video-captions-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nasaId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nasaId` | string | yes | The NASA video asset ID whose captions location to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "location": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `location` | string | Direct URL to the caption file for the video asset. |

## Native endpoint

Through the native NASA Image and Video Library API, this operation is `GET /captions/:nasa_id` (base URL `https://images-api.nasa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-captions-location.md) for the provider-specific parameters and requirements.

