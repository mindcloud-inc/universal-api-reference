# KEYZY: Update License SKU

Updates the connected SKU for a KEYZY license.

```
POST https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/update-license-sku/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KEYZY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/update-license-sku/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currentSkuNumber": "string",
    "newSkuNumber": "string",
    "serial": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/update-license-sku/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currentSkuNumber": "string",
      "newSkuNumber": "string",
      "serial": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currentSkuNumber` | string | yes | Current SKU number. |
| `newSkuNumber` | string | yes | New SKU number. |
| `serial` | string | yes | License serial number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | License update confirmation message. |

## Native endpoint

Through the native KEYZY API, this operation is `POST /licenses/update-sku` (base URL `https://api.keyzy.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-license-sku.md) for the provider-specific parameters and requirements.

