# Piloterr: Check Domain Malicious



```
POST https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/check-domain-malicious/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Piloterr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/check-domain-malicious/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/check-domain-malicious/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Domain or IP address to check for malicious reports. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "detections": [
        "string"
      ],
      "isMalicious": true,
      "query": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `detections` | array<string> |  |
| `isMalicious` | boolean |  |
| `query` | string |  |

## Native endpoint

Through the native Piloterr API, this operation is `GET /domain/malicious` (base URL `https://api.piloterr.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-domain-malicious.md) for the provider-specific parameters and requirements.

