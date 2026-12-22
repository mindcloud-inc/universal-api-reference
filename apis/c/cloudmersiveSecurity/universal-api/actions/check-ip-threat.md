# Cloudmersive Security: Check IP Threat

Checks an IP address for threats in Cloudmersive Security.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/check-ip-threat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Security `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/check-ip-threat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ipAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/check-ip-threat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ipAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ipAddress` | string | yes | IP address to check, for example 55.55.55.55. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "IsThreat": true,
      "ThreatType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `IsThreat` | boolean |  |
| `ThreatType` | string |  |

## Native endpoint

Through the native Cloudmersive Security API, this operation is `POST /security/threat-detection/network/ip/is-threat` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-ip-threat.md) for the provider-specific parameters and requirements.

