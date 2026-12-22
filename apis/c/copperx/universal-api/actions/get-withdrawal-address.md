# Copperx: Get Withdrawal Address

Retrieves a withdrawal address from Copperx.

```
POST https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-withdrawal-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Copperx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-withdrawal-address/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-withdrawal-address/run', {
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
| `id` | string | yes | Withdrawal address ID path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "chainId": 1,
      "createdAt": "string",
      "id": "string",
      "isDefault": true,
      "name": "Ava Chen",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `chainId` | number |  |
| `createdAt` | string |  |
| `id` | string |  |
| `isDefault` | boolean |  |
| `name` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Copperx API, this operation is `GET /organization/withdrawal-addresses/{id}` (base URL `https://api.copperx.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-withdrawal-address.md) for the provider-specific parameters and requirements.

