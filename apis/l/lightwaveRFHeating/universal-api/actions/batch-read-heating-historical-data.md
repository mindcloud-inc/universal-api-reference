# LightwaveRF Heating: Batch Read Heating Historical Data

Retrieves historical heating data from LightwaveRF Heating in batch.

```
POST https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/batch-read-heating-historical-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LightwaveRF Heating `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/batch-read-heating-historical-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "devices[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/batch-read-heating-historical-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "devices[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `devices[]` | array<object> | yes | The list of heating devices whose historical data should be read. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | number | no | The earliest timestamp to include in the batch historical data query. |
| `end` | number | no | The latest timestamp to include in the batch historical data query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "devices": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `devices` | array<object> | Batch historical data grouped by device. |

## Native endpoint

Through the native LightwaveRF Heating API, this operation is `POST /v1/data` (base URL `https://publicapi.lightwaverf.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-read-heating-historical-data.md) for the provider-specific parameters and requirements.

