# Mona AI: Check API Key Validity

Checks whether a Mona AI API key is valid.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/check-api-key-validity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/check-api-key-validity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/check-api-key-validity/run', {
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
      "message": "string",
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Validation status message from Mona. |
| `valid` | boolean | Whether the configured Mona API key is valid. |

## Native endpoint

Through the native Mona AI API, this operation is `POST /auth/checkIfAPIKeyIsValid` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-api-key-validity.md) for the provider-specific parameters and requirements.

