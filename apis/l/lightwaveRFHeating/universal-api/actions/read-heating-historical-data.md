# LightwaveRF Heating: Read Heating Historical Data

Retrieves historical heating data from LightwaveRF Heating.

```
POST https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/read-heating-historical-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LightwaveRF Heating `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/read-heating-historical-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "string",
    "featureId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/read-heating-historical-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "string",
      "featureId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | The LightwaveRF heating device identifier whose historical data should be read. |
| `featureId` | string | yes | The LightwaveRF heating feature identifier whose historical data should be read. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | number | no | The earliest timestamp in milliseconds to include in the historical data query. |
| `end` | number | no | The latest timestamp in milliseconds to include in the historical data query. |
| `limit` | number | no | The maximum number of historical records to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "deviceId": "string",
      "featureId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Historical heating data points. |
| `deviceId` | string | Device identifier. |
| `featureId` | string | Feature identifier. |

## Native endpoint

Through the native LightwaveRF Heating API, this operation is `GET /v1/data/{deviceId}/{featureId}` (base URL `https://publicapi.lightwaverf.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-heating-historical-data.md) for the provider-specific parameters and requirements.

