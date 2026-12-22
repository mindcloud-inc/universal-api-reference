# Cloudmersive Virus Scan: Scan Website for Threats

Scans a website for malicious content with Cloudmersive Virus Scan.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVirusScan/actions/scan-website-for-threats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Virus Scan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Website URL to scan for malicious content and threats. Must begin with http:// or https://. |

## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CleanResult` | boolean | True when the website scan finds no malicious content or threats. |
| `FoundViruses` | array<object> | Viruses found in website content, when any are detected. |
| `FoundViruses[].FileName` | string | File name or content item where the virus was found. |
| `FoundViruses[].VirusName` | string | Detected virus or malware name. |
| `WebsiteHttpResponseCode` | number | HTTP response code observed while scanning the website. |
| `WebsiteThreatType` | string | Threat category detected for the website, when any. |

## Native endpoint

Through the native Cloudmersive Virus Scan API, this operation is `POST /virus/scan/website` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scan-website-for-threats.md) for the provider-specific parameters and requirements.

