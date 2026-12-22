# OpenSea: Get NFT Metadata

Retrieves NFT metadata from OpenSea.

```
POST https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-nft-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSea `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-nft-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chain": "string",
    "contractAddress": "string",
    "tokenId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-nft-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chain": "string",
      "contractAddress": "string",
      "tokenId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain` | string | yes | The blockchain on which to filter the results |
| `contractAddress` | string | yes | The unique public blockchain identifier for the contract |
| `tokenId` | string | yes | The NFT token id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |

## Native endpoint

Through the native OpenSea API, this operation is `GET /api/v2/metadata/{chain}/{contractAddress}/{tokenId}` (base URL `https://api.opensea.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-nft-metadata.md) for the provider-specific parameters and requirements.

