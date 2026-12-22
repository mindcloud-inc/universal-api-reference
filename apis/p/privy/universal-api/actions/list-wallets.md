# Privy: List Wallets

Retrieves a list of wallets from Privy.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-wallets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-wallets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-wallets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chainType` | string | no | Optional wallet chain type filter. |
| `userId` | string | no | Optional user ID filter. |
| `authorizationKey` | string | no | Optional authorization key filter. |
| `externalId` | string | no | Optional external ID filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "address": "string",
          "chain_type": "string",
          "created_at": 1,
          "display_name": "Ava Chen",
          "external_id": "string",
          "id": "string",
          "policy_ids": [
            "string"
          ],
          "public_key": "string"
        }
      ],
      "next_cursor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].address` | string |  |
| `data[].chain_type` | string |  |
| `data[].created_at` | number |  |
| `data[].display_name` | string |  |
| `data[].external_id` | string |  |
| `data[].id` | string |  |
| `data[].policy_ids` | array<string> |  |
| `data[].public_key` | string |  |
| `next_cursor` | string |  |

## Native endpoint

Through the native Privy API, this operation is `GET /v1/wallets` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-wallets.md) for the provider-specific parameters and requirements.

