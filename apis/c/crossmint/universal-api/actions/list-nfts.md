# Crossmint: List NFTs

Retrieves NFTs from a Crossmint collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/list-nfts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crossmint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/list-nfts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "2b93e85e-d500-4f14-8a76-515c604e59ff",
    "page": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/list-nfts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "2b93e85e-d500-4f14-8a76-515c604e59ff",
      "page": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | Collection identifier. For credential-template-backed tests, use the template ID returned by Crossmint. Default: `2b93e85e-d500-4f14-8a76-515c604e59ff`. Example: `2b93e85e-d500-4f14-8a76-515c604e59ff`. |
| `page` | number | yes | Page number starting at 1. Default: `1`. |
| `perPage` | number | no | How many items to return in the page. Default: `20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "metadata": {},
      "onChain": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | NFT identifier returned by Crossmint. |
| `metadata` | object | NFT metadata object when available. |
| `onChain` | object | On-chain NFT status details. |

## Native endpoint

Through the native Crossmint API, this operation is `GET /2022-06-09/collections/:collectionId/nfts` (base URL `https://staging.crossmint.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-nfts.md) for the provider-specific parameters and requirements.

