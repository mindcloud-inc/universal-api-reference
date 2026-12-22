# Doppler Farhan Latif: Get Config Log

Retrieves a config log from Doppler.

```
POST https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/get-config-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doppler Farhan Latif `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/get-config-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string",
    "config": "string",
    "log": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/get-config-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string",
      "config": "string",
      "log": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Unique identifier for the project object. |
| `config` | string | yes | Name of the config object. |
| `log` | string | yes | Unique identifier for the log object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "log": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `log` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native Doppler Farhan Latif API, this operation is `GET /v3/configs/config/logs/log` (base URL `https://api.doppler.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-config-log.md) for the provider-specific parameters and requirements.

