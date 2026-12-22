# KEYZY: List License Products

Retrieves products related to a KEYZY license.

```
POST https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/list-license-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KEYZY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/list-license-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serial": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/list-license-products/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `serial` | string | yes | Serial number of the customer. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "active": true,
          "code": "string",
          "createdAt": "string",
          "filename": "Ava Chen",
          "id": 1,
          "key": "string",
          "maxHostCount": 1,
          "name": "Ava Chen",
          "signature": "string",
          "signatureTrial": "string",
          "updatedAt": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].active` | boolean | Whether the product is active. |
| `data[].code` | string | Product code. |
| `data[].createdAt` | string | Creation timestamp. |
| `data[].filename` | string | Filename. |
| `data[].id` | number | Product ID. |
| `data[].key` | string | Product key. |
| `data[].maxHostCount` | number | Maximum host count. |
| `data[].name` | string | Product name. |
| `data[].signature` | string | Signature value. |
| `data[].signatureTrial` | string | Trial signature value. |
| `data[].updatedAt` | string | Last update timestamp. |

## Native endpoint

Through the native KEYZY API, this operation is `POST /licenses/products` (base URL `https://api.keyzy.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-license-products.md) for the provider-specific parameters and requirements.

