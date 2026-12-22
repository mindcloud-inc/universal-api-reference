# LMNT: Account Info

Retrieves your account details from LMNT.

```
POST https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/account-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LMNT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/account-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "plan": {
        "character_limit": 1,
        "commercial_use_allowed": true,
        "professional_voice_limit": 1,
        "type": "string"
      },
      "usage": {
        "characters": 1,
        "credit_characters": 1,
        "instant_voices": 1,
        "period_end": 1,
        "professional_voices": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `plan` | object |  |
| `plan.character_limit` | number |  |
| `plan.commercial_use_allowed` | boolean |  |
| `plan.professional_voice_limit` | number |  |
| `plan.type` | string |  |
| `usage` | object |  |
| `usage.characters` | number |  |
| `usage.credit_characters` | number |  |
| `usage.instant_voices` | number |  |
| `usage.period_end` | number |  |
| `usage.professional_voices` | number |  |

## Native endpoint

Through the native LMNT API, this operation is `GET /v1/account` (base URL `https://api.lmnt.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/account-info.md) for the provider-specific parameters and requirements.

