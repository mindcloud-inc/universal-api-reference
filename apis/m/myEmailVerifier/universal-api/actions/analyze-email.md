# MyEmailVerifier: Analyze Email

Analyzes an email address in MyEmailVerifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/analyze-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyEmailVerifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/analyze-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/analyze-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "name@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The email address to analyze. Example: `name@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "analysis": {},
      "api_info": {},
      "email": "ava@example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `analysis` | object | Structured email-analysis result from MyEmailVerifier. |
| `api_info` | object | Credit and version metadata for the analysis request. |
| `email` | string | Email address that was analyzed. |
| `status` | string | Whether the analysis call succeeded. |

## Native endpoint

Through the native MyEmailVerifier API, this operation is `GET /email-analysis/analyze/:email/{{credentials.apiKey}}` (base URL `https://client.myemailverifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-email.md) for the provider-specific parameters and requirements.

