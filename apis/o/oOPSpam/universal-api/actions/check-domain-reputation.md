# OOPSpam: Check Domain Reputation

Checks a domain's reputation in OOPSpam.

```
POST https://connect.mindcloud.co/v2/universal/apps/oOPSpam/actions/check-domain-reputation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OOPSpam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oOPSpam/actions/check-domain-reputation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oOPSpam/actions/check-domain-reputation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Fully qualified domain name without protocol or www. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blocked": true,
      "blocker": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blocked` | boolean |  |
| `blocker[]` | string |  |

## Native endpoint

Through the native OOPSpam API, this operation is `POST /reputation/domain` (base URL `https://api.oopspam.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-domain-reputation.md) for the provider-specific parameters and requirements.

