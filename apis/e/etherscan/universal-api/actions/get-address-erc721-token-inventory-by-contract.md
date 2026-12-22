# Etherscan: Get Address ERC721 Token Inventory by Contract

Retrieves ERC721 token inventory by contract for an address.

```
POST https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/get-address-erc721-token-inventory-by-contract/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Etherscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/get-address-erc721-token-inventory-by-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string",
    "contractAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/get-address-erc721-token-inventory-by-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string",
      "contractAddress": "string"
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
| `address` | string | yes |  |
| `contractAddress` | string | yes |  |
| `page` | number | no | Default: `1`. |
| `offset` | number | no | Default: `100`. |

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

Through the native Etherscan API, this operation is `GET /v2/api` (base URL `https://api.etherscan.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-address-erc721-token-inventory-by-contract.md) for the provider-specific parameters and requirements.

