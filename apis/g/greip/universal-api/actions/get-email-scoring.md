# Greip - Fraud Prevention: Get Email Scoring

Retrieves email risk scoring from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-email-scoring/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-email-scoring/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-email-scoring/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The email address to score. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blacklisted": true,
      "domain": {},
      "isDisposable": true,
      "isFree": true,
      "isRoleBased": true,
      "isValid": true,
      "reason": "string",
      "score": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blacklisted` | boolean |  |
| `domain` | object |  |
| `isDisposable` | boolean |  |
| `isFree` | boolean |  |
| `isRoleBased` | boolean |  |
| `isValid` | boolean |  |
| `reason` | string |  |
| `score` | number |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /scoring/email` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-scoring.md) for the provider-specific parameters and requirements.

