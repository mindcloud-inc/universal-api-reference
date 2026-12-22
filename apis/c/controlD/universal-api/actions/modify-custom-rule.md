# Control D: Modify Custom Rule

Updates a custom rule in Control D.

```
POST https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-custom-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Control D `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-custom-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string",
    "do": 1,
    "status": 1,
    "hostnames[]": [
      "Ava Chen"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-custom-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string",
      "do": 1,
      "status": 1,
      "hostnames[]": ["Ava Chen"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileId` | string | yes | Primary key (PK) of the profile |
| `do` | number | yes | Rule type. 0 = BLOCK. 1 = BYPASS, 2 = SPOOF, 3 = REDIRECT. |
| `status` | number | yes | Status of the rule. |
| `via` | string | no | Spoof/Redirect target. If SPOOF, this can be an IP or hostname. If REDIRECT, this must be a valid proxy identifier. <<glossary:Via>> |
| `viaV6` | string | no | If SPOOF this can be a valid IPv6 address (AAAA record) |
| `group` | number | no | ID of the folder to create this rule in. |
| `hostnames[]` | array<string> | yes | Array of hostnames |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Control D API returns.

## Native endpoint

Through the native Control D API, this operation is `PUT /profiles/:profileId/rules` (base URL `https://api.controld.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/modify-custom-rule.md) for the provider-specific parameters and requirements.

