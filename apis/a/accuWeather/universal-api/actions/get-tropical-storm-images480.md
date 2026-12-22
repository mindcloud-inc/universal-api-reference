# AccuWeather: Get Radar And Satellite Imagery 480

Retrieves 480px radar and satellite imagery from AccuWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-tropical-storm-images480/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-tropical-storm-images480/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationKey": "349727",
    "resolution": "480x480"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-tropical-storm-images480/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationKey": "349727",
      "resolution": "480x480"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationKey` | string | yes | Required AccuWeather location key. Default: `349727`. |
| `resolution` | string | yes | Required image size. Default: `480x480`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Link": "https://example.com",
      "MobileLink": "https://example.com",
      "Radar": {},
      "Satellite": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Link` | string |  |
| `MobileLink` | string |  |
| `Radar` | object |  |
| `Satellite` | object |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /imagery/v1/maps/radsat/:resolution/:locationKey` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tropical-storm-images480.md) for the provider-specific parameters and requirements.

