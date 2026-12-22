# LightwaveRF Heating: Get Structure

Retrieves a structure from LightwaveRF Heating.

```
POST https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/get-structure/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LightwaveRF Heating `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/get-structure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "structureId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightwaveRFHeating/actions/get-structure/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "structureId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `structureId` | string | yes | The LightwaveRF structure identifier to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "rooms": [
        {}
      ],
      "zones": [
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
| `id` | string | Structure identifier. |
| `name` | string | Structure name. |
| `rooms` | array<object> | Rooms in the structure. |
| `zones` | array<object> | Zones in the structure. |

## Native endpoint

Through the native LightwaveRF Heating API, this operation is `GET /v1/structure/{structureId}` (base URL `https://publicapi.lightwaverf.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-structure.md) for the provider-specific parameters and requirements.

