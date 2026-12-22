# <img src="https://images.mindcloud.co/apps/icons/favicon-api-tophhie-cloud-48x48_1778074107265.png" alt="Tophhie Cloud logo" width="28" height="28"> Tophhie Cloud: Universal API

Public cloud utility APIs for Microsoft Entra tenant information, identifier conversion, domain intelligence, IP checks, generated identifiers, Tophhie Cloud Blog content, and Tophhie Social public statistics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tophhieCloud/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tophhie.cloud
- **Vendor API docs:** https://api.tophhie.cloud

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check IP](actions/check-ip.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/check-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

## Actions (24)

### Apple Os Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Apple OS Version](actions/get-apple-os-version.md) | read | Retrieves the latest Apple OS version for a device in Tophhie Cloud. |

### Blog Author

| Action | Operation | Description |
| --- | --- | --- |
| [List Blog Authors](actions/list-blog-authors.md) | read | Retrieves blog authors from Tophhie Cloud. |

### Blog Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog Info](actions/get-blog-info.md) | read | Retrieves blog information from Tophhie Cloud. |

### Blog Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog Post](actions/get-blog-post.md) | read | Retrieves a blog post from Tophhie Cloud. |
| [List Blog Posts](actions/list-blog-posts.md) | read | Retrieves blog posts from Tophhie Cloud. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain](actions/get-domain.md) | read | Retrieves domain details from Tophhie Cloud. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Tophhie Cloud. |

### Entra Id Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Entra ID](actions/convert-entra-id.md) | read | Converts an Entra ID object ID or SID in Tophhie Cloud. |
| [Convert Entra IDs](actions/convert-entra-ids.md) | read |  |

### Entra Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant Info](actions/get-tenant-info.md) | read |  |

### Guid

| Action | Operation | Description |
| --- | --- | --- |
| [Generate GUIDs](actions/generate-guids.md) | read | Generates one or more GUIDs in Tophhie Cloud. |

### Ip Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check IP](actions/check-ip.md) | read |  |

### Microsoft 365 Message Center Blog Post

| Action | Operation | Description |
| --- | --- | --- |
| [List M365 Message Center Blog Posts](actions/list-m365-message-center-blog-posts.md) | read | Retrieves Microsoft 365 Message Center blog posts from Tophhie Cloud. |

### Pds Accessibility Score

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDS Accessibility Score](actions/get-pds-accessibility-score.md) | read |  |

### Pds Blob Storage Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDS Blob Storage Stats](actions/get-pds-blob-storage-stats.md) | read | Retrieves PDS blob storage stats from Tophhie Cloud. |

### Pds Blob Storage Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDS Blob Storage Usage](actions/get-pds-blob-storage-usage.md) | read | Retrieves PDS blob storage usage from Tophhie Cloud. |
| [Get PDS Blob Storage Usage By DID](actions/get-pds-blob-storage-usage-by-did.md) | read | Retrieves PDS blob storage usage by DID from Tophhie Cloud. |

### Pds Bluesky Heatmap

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDS Bluesky Heatmap](actions/get-pds-bluesky-heatmap.md) | read | Retrieves PDS Bluesky heatmap data from Tophhie Cloud. |

### Pds Handle Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Verify PDS Handle](actions/verify-pds-handle.md) | read | Verifies PDS handle availability in Tophhie Cloud. |

### Pds Repository

| Action | Operation | Description |
| --- | --- | --- |
| [List PDS Repositories](actions/list-pds-repositories.md) | read | Retrieves PDS repositories from Tophhie Cloud. |

### Pds Tls Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check PDS TLS Domain](actions/check-pds-tls-domain.md) | read | Verifies PDS TLS eligibility for a domain or handle in Tophhie Cloud. |

### Pds Uptime Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDS Uptime Stats](actions/get-pds-uptime-stats.md) | read | Retrieves PDS uptime statistics from Tophhie Cloud. |

### Redirect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Redirect](actions/get-redirect.md) | read |  |

### Timestamp Ticks

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Timestamp Ticks](actions/generate-timestamp-ticks.md) | read | Retrieves UTC timestamp ticks from Tophhie Cloud. |

