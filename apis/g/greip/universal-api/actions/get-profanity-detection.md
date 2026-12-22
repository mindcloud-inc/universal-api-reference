# Greip - Fraud Prevention: Get Profanity Detection

Detects profanity in text with Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-profanity-detection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-profanity-detection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-profanity-detection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text to analyze for profanity or abusive language. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isML": true,
      "isSafe": true,
      "riskScore": 1,
      "text": "string",
      "totalBadWords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isML` | boolean |  |
| `isSafe` | boolean |  |
| `riskScore` | number |  |
| `text` | string |  |
| `totalBadWords` | number |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /scoring/profanity` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profanity-detection.md) for the provider-specific parameters and requirements.

