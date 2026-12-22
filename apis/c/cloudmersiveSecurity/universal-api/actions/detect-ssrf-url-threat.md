# Cloudmersive Security: Detect SSRF URL Threat

Checks a URL for SSRF threats in Cloudmersive Security.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-ssrf-url-threat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Security `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-ssrf-url-threat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/detect-ssrf-url-threat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL to check for SSRF threat risk. |
| `blockedDomains[]` | array<string> | no | Optional domains to block. Each entry blocks that domain and its subdomains. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CleanURL": true,
      "ThreatLevel": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CleanURL` | boolean |  |
| `ThreatLevel` | string | Possible values include High, Medium, Low, and None. |

## Native endpoint

Through the native Cloudmersive Security API, this operation is `POST /security/threat-detection/network/url/ssrf/detect` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-ssrf-url-threat.md) for the provider-specific parameters and requirements.

