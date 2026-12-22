# SignalWire: Get SIP Gateway

Retrieves a SIP gateway from SignalWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/get-sip-gateway/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/get-sip-gateway/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/get-sip-gateway/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique ID of a SIP Gateway. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "display_name": "Ava Chen",
      "id": "string",
      "project_id": "string",
      "sip_gateway": {
        "ciphers": [
          "string"
        ],
        "codecs": [
          "string"
        ],
        "encryption": "string",
        "id": "string",
        "name": "Ava Chen",
        "uri": "string"
      },
      "type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Timestamp when the resource was created. |
| `display_name` | string | Display name of the SIP Gateway. |
| `id` | string | Unique ID of the resource. |
| `project_id` | string | Project ID associated with the resource. |
| `sip_gateway.ciphers` | array<string> | List of supported SIP ciphers. |
| `sip_gateway.codecs` | array<string> | List of supported codecs. |
| `sip_gateway.encryption` | string | Specifies the encryption requirement. |
| `sip_gateway.id` | string | Unique ID of the SIP Gateway. |
| `sip_gateway.name` | string | Display name of the SIP Gateway. |
| `sip_gateway.uri` | string | The URI for the SIP Gateway. |
| `type` | string | Type of the resource. |
| `updated_at` | date | Timestamp when the resource was last updated. |

## Native endpoint

Through the native SignalWire API, this operation is `GET /fabric/resources/sip_gateways/{id}` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sip-gateway.md) for the provider-specific parameters and requirements.

