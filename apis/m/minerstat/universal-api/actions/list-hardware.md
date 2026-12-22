# Minerstat: List Hardware

Retrieves mining hardware from the Minerstat catalog.

```
POST https://connect.mindcloud.co/v2/universal/apps/minerstat/actions/list-hardware/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Minerstat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minerstat/actions/list-hardware/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minerstat/actions/list-hardware/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | no | Hardware category like gpu or asic. Example: `gpu`. |
| `brand` | string | no | Manufacturer or marketplace like antminer. Example: `antminer`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "algorithms": {},
      "brand": "string",
      "id": "string",
      "name": "Ava Chen",
      "specs": {},
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `algorithms` | object |  |
| `brand` | string |  |
| `id` | string |  |
| `name` | string |  |
| `specs` | object |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Minerstat API, this operation is `GET /v2/hardware` (base URL `https://api.minerstat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-hardware.md) for the provider-specific parameters and requirements.

