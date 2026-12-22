# Unkey: List API keys

Retrieves API keys from Unkey for an API namespace.

```
POST https://connect.mindcloud.co/v2/universal/apps/unkey/actions/list-api-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unkey `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unkey/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apiId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unkey/actions/list-api-keys/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apiId": "string"
    },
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
| `apiId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        [
          {}
        ]
      ],
      "meta": {
        "requestId": "string"
      },
      "pagination": {
        "cursor": "string",
        "hasMore": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> |  |
| `data[].createdAt` | number |  |
| `data[].credits` | object |  |
| `data[].credits.refill` | object |  |
| `data[].credits.refill.amount` | number |  |
| `data[].credits.refill.interval` | string |  |
| `data[].credits.refill.refillDay` | number |  |
| `data[].credits.remaining` | number |  |
| `data[].enabled` | boolean |  |
| `data[].expires` | number |  |
| `data[].identity` | object |  |
| `data[].identity.externalId` | string |  |
| `data[].identity.id` | string |  |
| `data[].identity.meta` | object |  |
| `data[].identity.ratelimits[]` | array<object> |  |
| `data[].identity.ratelimits[].autoApply` | boolean |  |
| `data[].identity.ratelimits[].duration` | number |  |
| `data[].identity.ratelimits[].id` | string |  |
| `data[].identity.ratelimits[].limit` | number |  |
| `data[].identity.ratelimits[].name` | string |  |
| `data[].keyId` | string |  |
| `data[].lastUsedAt` | number |  |
| `data[].meta` | object |  |
| `data[].name` | string |  |
| `data[].permissions[]` | array<string> |  |
| `data[].plaintext` | string |  |
| `data[].ratelimits[]` | array<object> |  |
| `data[].ratelimits[].autoApply` | boolean |  |
| `data[].ratelimits[].duration` | number |  |
| `data[].ratelimits[].id` | string |  |
| `data[].ratelimits[].limit` | number |  |
| `data[].ratelimits[].name` | string |  |
| `data[].roles[]` | array<string> |  |
| `data[].start` | string |  |
| `data[].updatedAt` | number |  |
| `meta` | object |  |
| `meta.requestId` | string |  |
| `pagination` | object |  |
| `pagination.cursor` | string |  |
| `pagination.hasMore` | boolean |  |

## Native endpoint

Through the native Unkey API, this operation is `POST /v2/apis.listKeys` (base URL `https://api.unkey.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-api-keys.md) for the provider-specific parameters and requirements.

