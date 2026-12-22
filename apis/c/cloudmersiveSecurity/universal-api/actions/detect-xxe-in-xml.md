# Cloudmersive Security: Detect XXE in XML

Detects XXE threats in XML with Cloudmersive Security.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-xxe-in-xml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Security `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-xxe-in-xml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "xmlText": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-xxe-in-xml/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "xmlText": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `xmlText` | string | yes | XML text input to scan for XML External Entity attacks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ContainedXxe": true,
      "Successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ContainedXxe` | boolean |  |
| `Successful` | boolean |  |

## Native endpoint

Through the native Cloudmersive Security API, this operation is `POST /security/threat-detection/content/xxe/detect/xml/string` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-xxe-in-xml.md) for the provider-specific parameters and requirements.

