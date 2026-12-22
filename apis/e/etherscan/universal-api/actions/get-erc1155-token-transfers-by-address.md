# Etherscan: Get ERC1155 Token Transfers by Address

Retrieves ERC1155 token transfers for an address.

```
POST https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/get-erc1155-token-transfers-by-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Etherscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/get-erc1155-token-transfers-by-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/get-erc1155-token-transfers-by-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chainId` | string | no | Default: `1`. |
| `contractAddress` | string | no |  |
| `address` | string | yes |  |
| `startBlock` | number | no | Default: `0`. |
| `endBlock` | number | no | Default: `999999999`. |
| `page` | number | no | Default: `1`. |
| `offset` | number | no | Default: `100`. |
| `sort` | string | no | Default: `asc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "result": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `result` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native Etherscan API, this operation is `GET /v2/api` (base URL `https://api.etherscan.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-erc1155-token-transfers-by-address.md) for the provider-specific parameters and requirements.

