# Quantum Digital: List User Designs



```
POST https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-user-designs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantum Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-user-designs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-user-designs/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "lastUsed": "2026-05-07T12:00:00.000Z",
      "prettyService": "string",
      "productTypeName": "Ava Chen",
      "whichSides": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Design description or name. |
| `id` | string | Provider identifier for the design. |
| `lastUsed` | date | Last used timestamp. |
| `prettyService` | string | Human-readable service name. |
| `productTypeName` | string | Product type label. |
| `whichSides` | string | Printable sides summary. |

## Native endpoint

Through the native Quantum Digital API, this operation is `GET /v1/userdesigns` (base URL `https://api.quantumdigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-designs.md) for the provider-specific parameters and requirements.

