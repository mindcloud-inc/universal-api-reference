# Crossmint: Set Royalties

Updates collection royalties in Crossmint.

```
POST https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/set-royalties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crossmint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/set-royalties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "recipients[0].address": "0x1234567890123456789012345678901234567890",
    "recipients[0].basisPoints": "100"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/set-royalties/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "recipients[0].address": "0x1234567890123456789012345678901234567890",
      "recipients[0].basisPoints": "100"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | Collection identifier. |
| `recipients[0].address` | string | yes | Royalty recipient address. Example: `0x1234567890123456789012345678901234567890`. |
| `recipients[0].basisPoints` | number | yes | Royalty share in basis points. Default: `100`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Crossmint API returns.

## Native endpoint

Through the native Crossmint API, this operation is `PUT /v1-alpha1/minting/collections/:collectionId/royalties` (base URL `https://staging.crossmint.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-royalties.md) for the provider-specific parameters and requirements.

