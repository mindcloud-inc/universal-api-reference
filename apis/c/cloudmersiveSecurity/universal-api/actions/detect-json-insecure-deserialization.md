# Cloudmersive Security: Detect JSON Insecure Deserialization

Detects JSON insecure deserialization attacks in Cloudmersive Security.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-json-insecure-deserialization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Security `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-json-insecure-deserialization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jsonText": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-json-insecure-deserialization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jsonText": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jsonText` | string | yes | JSON text input to scan for insecure deserialization attacks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ContainedJsonInsecureDeserializationAttack": true,
      "OriginalInput": "string",
      "Successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ContainedJsonInsecureDeserializationAttack` | boolean |  |
| `OriginalInput` | string |  |
| `Successful` | boolean |  |

## Native endpoint

Through the native Cloudmersive Security API, this operation is `POST /security/threat-detection/content/insecure-deserialization/json/detect/string` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-json-insecure-deserialization.md) for the provider-specific parameters and requirements.

