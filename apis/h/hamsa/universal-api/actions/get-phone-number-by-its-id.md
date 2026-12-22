# Hamsa: Get Phone Number by its ID

Retrieves a phone number from Hamsa by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-phone-number-by-its-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hamsa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-phone-number-by-its-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-phone-number-by-its-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pid": "string",
      "pid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pid` | string | yes |  |
| `pid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "label": "string",
      "number": "string",
      "sipInboundConfigs": {
        "originationUri": "string"
      },
      "sipOutboundConfigs": {
        "address": "string",
        "transportType": "string"
      },
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": "string",
      "voiceAgent": {
        "id": "string",
        "name": "Ava Chen"
      },
      "voiceAgentId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `id` | string |  |
| `label` | string |  |
| `number` | string |  |
| `sipInboundConfigs.originationUri` | string |  |
| `sipOutboundConfigs.address` | string |  |
| `sipOutboundConfigs.transportType` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `userId` | string |  |
| `voiceAgent.id` | string |  |
| `voiceAgent.name` | string |  |
| `voiceAgentId` | string |  |

## Native endpoint

Through the native Hamsa API, this operation is `GET /v1/voice-agents/phone-number` (base URL `https://api.tryhamsa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-phone-number-by-its-id.md) for the provider-specific parameters and requirements.

