# NextDNS: Get Security Settings

Retrieves security settings for a NextDNS profile.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-security-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NextDNS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-security-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-security-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileId` | string | yes | NextDNS profile ID. Defaults to the profile ID stored on the connection when available. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiThreatDetection": true,
      "cryptojacking": true,
      "csam": true,
      "ddns": true,
      "dga": true,
      "dnsRebinding": true,
      "googleSafeBrowsing": true,
      "idnHomographs": true,
      "nrd": true,
      "parking": true,
      "threatIntelligenceFeeds": true,
      "tlds": [
        {}
      ],
      "typosquatting": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiThreatDetection` | boolean |  |
| `cryptojacking` | boolean |  |
| `csam` | boolean |  |
| `ddns` | boolean |  |
| `dga` | boolean |  |
| `dnsRebinding` | boolean |  |
| `googleSafeBrowsing` | boolean |  |
| `idnHomographs` | boolean |  |
| `nrd` | boolean |  |
| `parking` | boolean |  |
| `threatIntelligenceFeeds` | boolean |  |
| `tlds` | array<object> |  |
| `typosquatting` | boolean |  |

## Native endpoint

Through the native NextDNS API, this operation is `GET /profiles/:profile/security` (base URL `https://api.nextdns.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-security-settings.md) for the provider-specific parameters and requirements.

