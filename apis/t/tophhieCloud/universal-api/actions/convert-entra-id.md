# Tophhie Cloud: Convert Entra ID

Converts an Entra ID object ID or SID in Tophhie Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/convert-entra-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/convert-entra-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/convert-entra-id/run', {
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
| `id` | string | yes | The Entra Object ID or SID to convert. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "convertDirection": "string",
      "errorMessage": "string",
      "originalId": "string",
      "returnId": "string",
      "support": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `convertDirection` | string | Conversion direction. |
| `errorMessage` | string | Conversion error message when present. |
| `originalId` | string | Original submitted ID. |
| `returnId` | string | Converted ID value. |
| `support` | object | Tophhie Cloud API support details. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /entra/convertid/{id}` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-entra-id.md) for the provider-specific parameters and requirements.

