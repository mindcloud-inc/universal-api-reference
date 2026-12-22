# Tomba: Email Verifier

Verifies an email address in Tomba.

```
POST https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-verifier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tomba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-verifier/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-verifier/run', {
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
| `email` | string | yes | Email address to verify. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `enrichMobile` | boolean | no | Include phone data when available. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": {
        "accept_all": true,
        "disposable": true,
        "email": "ava@example.com",
        "result": "ava@example.com",
        "score": 1,
        "status": "ava@example.com"
      },
      "sources": [
        {
          "uri": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email.accept_all` | boolean |  |
| `email.disposable` | boolean |  |
| `email.email` | string |  |
| `email.result` | string |  |
| `email.score` | number |  |
| `email.status` | string |  |
| `sources[].uri` | string |  |

## Native endpoint

Through the native Tomba API, this operation is `GET /email-verifier` (base URL `https://api.tomba.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-verifier.md) for the provider-specific parameters and requirements.

