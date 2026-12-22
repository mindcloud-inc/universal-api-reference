# Cloudmersive Virus Scan Universal API Examples

These examples use the MindCloud API key and Cloudmersive Virus Scan connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Scan Website for Threats

Scans a website for malicious content with Cloudmersive Virus Scan.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVirusScan/actions/scan-website-for-threats/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVirusScan/actions/scan-website-for-threats/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "CleanResult": true,
      "FoundViruses": [
        {
          "FileName": "Ava Chen",
          "VirusName": "Ava Chen"
        }
      ],
      "WebsiteHttpResponseCode": 1,
      "WebsiteThreatType": "string"
    }
  ],
  "meta": {}
}
```

See the full [Scan Website for Threats action reference](actions/scan-website-for-threats.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudmersiveVirusScan/latest/actions/scan-website-for-threats).
