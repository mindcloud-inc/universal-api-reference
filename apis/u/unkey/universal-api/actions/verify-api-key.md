# Unkey: Verify API key

Verifies an API key in Unkey.

```
POST https://connect.mindcloud.co/v2/universal/apps/unkey/actions/verify-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unkey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unkey/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unkey/actions/verify-api-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "code": "string",
        "credits": 1,
        "enabled": true,
        "expires": 1,
        "identity": {
          "externalId": "string",
          "id": "string",
          "meta": {},
          "ratelimits": [
            [
              {}
            ]
          ]
        },
        "keyId": "string",
        "meta": {},
        "name": "Ava Chen",
        "permissions": [
          [
            "string"
          ]
        ],
        "ratelimits": [
          [
            {}
          ]
        ],
        "roles": [
          [
            "string"
          ]
        ],
        "valid": true
      },
      "meta": {
        "requestId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.code` | string |  |
| `data.credits` | number |  |
| `data.enabled` | boolean |  |
| `data.expires` | number |  |
| `data.identity` | object |  |
| `data.identity.externalId` | string |  |
| `data.identity.id` | string |  |
| `data.identity.meta` | object |  |
| `data.identity.ratelimits[]` | array<object> |  |
| `data.identity.ratelimits[].autoApply` | boolean |  |
| `data.identity.ratelimits[].duration` | number |  |
| `data.identity.ratelimits[].id` | string |  |
| `data.identity.ratelimits[].limit` | number |  |
| `data.identity.ratelimits[].name` | string |  |
| `data.keyId` | string |  |
| `data.meta` | object |  |
| `data.name` | string |  |
| `data.permissions[]` | array<string> |  |
| `data.ratelimits[]` | array<object> |  |
| `data.ratelimits[].autoApply` | boolean |  |
| `data.ratelimits[].duration` | number |  |
| `data.ratelimits[].exceeded` | boolean |  |
| `data.ratelimits[].id` | string |  |
| `data.ratelimits[].limit` | number |  |
| `data.ratelimits[].name` | string |  |
| `data.ratelimits[].remaining` | number |  |
| `data.ratelimits[].reset` | number |  |
| `data.roles[]` | array<string> |  |
| `data.valid` | boolean |  |
| `meta` | object |  |
| `meta.requestId` | string |  |

## Native endpoint

Through the native Unkey API, this operation is `POST /v2/keys.verifyKey` (base URL `https://api.unkey.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-api-key.md) for the provider-specific parameters and requirements.

