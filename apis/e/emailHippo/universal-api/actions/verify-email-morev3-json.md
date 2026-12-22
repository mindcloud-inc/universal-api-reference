# Email Hippo: Verify Email (MORE V3 JSON)

Verifies an email address with Email Hippo MORE V3 JSON.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/verify-email-morev3-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Email Hippo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/verify-email-morev3-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/verify-email-morev3-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "name@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | The email address to verify. Example: `name@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "diagnostic": {},
      "disposition": {},
      "domain": "string",
      "emailVerification": {},
      "hippoTrust": {},
      "infrastructure": {},
      "meta": {},
      "performance": {},
      "sendAssess": {},
      "social": {},
      "spamAssess": {},
      "spamTrapAssess": {},
      "version": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `diagnostic` | object |  |
| `disposition` | object |  |
| `domain` | string |  |
| `emailVerification` | object |  |
| `hippoTrust` | object |  |
| `infrastructure` | object |  |
| `meta` | object |  |
| `performance` | object |  |
| `sendAssess` | object |  |
| `social` | object |  |
| `spamAssess` | object |  |
| `spamTrapAssess` | object |  |
| `version` | object |  |

## Native endpoint

Through the native Email Hippo API, this operation is `GET v3/more/json/{{credentials.apiKey}}/:emailAddress` (base URL `https://api.hippoapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-morev3-json.md) for the provider-specific parameters and requirements.

