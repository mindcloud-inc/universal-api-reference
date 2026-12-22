# Cryptolens: Get Keys

Retrieves license keys for a product from Cryptolens.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptolens `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-keys/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | number | yes | The product id. |
| `page` | number | no | If there are more than 100 keys, only 99 will be returned on the first page. Increment this parameter by 1 to obtain the remaining licenses. Default: `1`. |
| `orderBy` | string | no | Specifies the way to order the result. |
| `searchQuery` | string | no | Restricts the result to only the license keys that satisfy the criterion. |
| `globalId` | number | no | If you need to find a specific license key, set this parameter to its ID for a faster response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "licenseKey": [
        {}
      ],
      "pageCount": 1,
      "returned": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `licenseKey` | array<object> | Get Keys response field `licenseKey` from Cryptolens docs example. |
| `pageCount` | number | Get Keys response field `pageCount` from Cryptolens docs example. |
| `returned` | number | Get Keys response field `returned` from Cryptolens docs example. |
| `total` | number | Get Keys response field `total` from Cryptolens docs example. |

## Native endpoint

Through the native Cryptolens API, this operation is `GET /api/product/GetKeys` (base URL `https://api.cryptolens.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-keys.md) for the provider-specific parameters and requirements.

