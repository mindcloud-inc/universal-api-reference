# Memberstack: Verify Member Token



```
POST https://connect.mindcloud.co/v2/universal/apps/memberstack/actions/verify-member-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Memberstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memberstack/actions/verify-member-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "token": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/memberstack/actions/verify-member-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "token": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | string | yes | Member JWT token to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auth": {},
      "customFields": {},
      "id": "string",
      "metaData": {},
      "permissions": [
        "string"
      ],
      "valid": true,
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auth` | object |  |
| `customFields` | object |  |
| `id` | string |  |
| `metaData` | object |  |
| `permissions` | array<string> |  |
| `valid` | boolean |  |
| `verified` | boolean |  |

## Native endpoint

Through the native Memberstack API, this operation is `POST /members/verify-token` (base URL `https://admin.memberstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-member-token.md) for the provider-specific parameters and requirements.

