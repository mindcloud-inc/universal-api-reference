# <img src="https://images.mindcloud.co/apps/icons/cloudmersive-icon_1777994645825.png" alt="Cloudmersive Virus Scan logo" width="28" height="28"> Cloudmersive Virus Scan: Universal API

Scan files, websites, and content with Cloudmersive Virus Scan to detect viruses, malware, and related security threats.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudmersiveVirusScan/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudmersive.com/virus-api
- **Vendor API docs:** https://api.cloudmersive.com/docs/virus.asp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Scan Website for Threats](actions/scan-website-for-threats.md):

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

## Actions (3)

### Advanced Virus Scan Result

| Action | Operation | Description |
| --- | --- | --- |
| [Advanced Scan File for Viruses](actions/advanced-scan-file-for-viruses.md) | read | Performs an advanced file virus scan with Cloudmersive Virus Scan. |

### Virus Scan Result

| Action | Operation | Description |
| --- | --- | --- |
| [Scan File for Viruses](actions/scan-file-for-viruses.md) | read | Scans a file for viruses with Cloudmersive Virus Scan. |

### Website Scan Result

| Action | Operation | Description |
| --- | --- | --- |
| [Scan Website for Threats](actions/scan-website-for-threats.md) | read | Scans a website for malicious content with Cloudmersive Virus Scan. |

