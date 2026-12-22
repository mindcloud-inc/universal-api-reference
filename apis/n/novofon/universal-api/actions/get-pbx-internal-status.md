# Novofon: Get PBX Internal Status

Retrieves PBX internal status from Novofon.

```
POST https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-pbx-internal-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novofon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-pbx-internal-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pbxSip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-pbx-internal-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pbxSip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pbxSip` | string | yes | PBX internal number to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isOnline": "string",
      "number": "string",
      "pbxId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isOnline` | string |  |
| `number` | string |  |
| `pbxId` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Novofon API, this operation is `GET /v1/pbx/internal/:pbxSip/status/` (base URL `https://api.novofon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pbx-internal-status.md) for the provider-specific parameters and requirements.

