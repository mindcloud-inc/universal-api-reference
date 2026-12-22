# Airzone Cloud: Get Webserver Status

Retrieves webserver status and config from Airzone Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/get-webserver-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airzone Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/get-webserver-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "installationId": "string",
    "wsId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/get-webserver-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "installationId": "string",
      "wsId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `devices` | string | no | Optional flag. Set to `1` to include device data when the authenticated user is an installation admin. |
| `installationId` | string | yes | The installation ID that owns the webserver. |
| `wsId` | string | yes | The Airzone webserver identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {},
      "devices": [
        {}
      ],
      "status": {},
      "ws_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config` | object | Webserver configuration object. |
| `devices` | array<object> | Webserver devices when requested and authorized. |
| `status` | object | Webserver status object. |
| `ws_type` | string | Webserver type. |

## Native endpoint

Through the native Airzone Cloud API, this operation is `GET /devices/ws/{wsId}/status` (base URL `https://m.airzonecloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webserver-status.md) for the provider-specific parameters and requirements.

