# Infura Ethereum: Create Access List

Retrieves an access list from Infura Ethereum.

```
POST https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/create-access-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infura Ethereum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/create-access-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params[0][data]": "0x313ce567",
    "params[0][to]": "0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2",
    "params[1]": "latest"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/create-access-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params[0][data]": "0x313ce567",
      "params[0][to]": "0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2",
      "params[1]": "latest"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params[0][data]` | string | yes | ABI-encoded function selector and arguments used for access-list generation. Example: `0x313ce567`. |
| `params[0][to]` | string | yes | The target contract or recipient address for the access-list simulation. Example: `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`. |
| `params[1]` | string | yes | The block number or canonical tag to simulate against. Example: `latest`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessList": [
        {}
      ],
      "gasUsed": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessList` | array<object> | The generated EIP-2930 access list entries. |
| `gasUsed` | string | The estimated gas used as a hex quantity. |

## Native endpoint

Through the native Infura Ethereum API, this operation is `POST /v3/:apiKey` (base URL `https://mainnet.infura.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-access-list.md) for the provider-specific parameters and requirements.

