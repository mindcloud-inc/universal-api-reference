# <img src="https://images.mindcloud.co/apps/icons/cloudmersive-icon_1777489847981.png" alt="Cloudmersive Security logo" width="28" height="28"> Cloudmersive Security: Universal API

Detects and blocks security threats in strings, URLs, and IP addresses using Cloudmersive Security Threat Detection APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudmersiveSecurity/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudmersive.com/security-threat-detection-api
- **Vendor API docs:** https://api.cloudmersive.com/docs/security.asp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check IP Bot Status](actions/check-ip-bot-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveSecurity/actions/check-ip-bot-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ipAddress": "string"
  }
}'
```

## Actions (9)

### Ip Bot Check Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check IP Bot Status](actions/check-ip-bot-status.md) | read | Checks an IP address for bot threats in Cloudmersive Security. |

### Ip Threat Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check IP Threat](actions/check-ip-threat.md) | read | Checks an IP address for threats in Cloudmersive Security. |

### Json Threat Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect JSON Insecure Deserialization](actions/detect-json-insecure-deserialization.md) | read | Detects JSON insecure deserialization attacks in Cloudmersive Security. |

### Sql Injection Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect SQL Injection](actions/detect-sql-injection.md) | read | Detects SQL injection threats in Cloudmersive Security. |

### Ssrf Url Threat Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect SSRF URL Threat](actions/detect-ssrf-url-threat.md) | read | Checks a URL for SSRF threats in Cloudmersive Security. |

### Threat Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Threats in Text](actions/detect-threats-in-text.md) | read | Detects threats in text with Cloudmersive Security. |

### Tor Node Check Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check Tor Exit Node](actions/check-tor-exit-node.md) | read | Checks whether an IP is a Tor node in Cloudmersive Security. |

### Xss Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect and Normalize XSS](actions/detect-and-normalize-xss.md) | read | Detects and normalizes XSS threats in Cloudmersive Security. |

### Xxe Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect XXE in XML](actions/detect-xxe-in-xml.md) | read | Detects XXE threats in XML with Cloudmersive Security. |

