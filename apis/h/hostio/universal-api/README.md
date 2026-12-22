# Host.io: Universal API

Analyze domains, DNS, related domains, and web metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hostio/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://host.io
- **Vendor API docs:** https://host.io/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Domain Full Details](actions/get-domain-full-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-full-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "google.com"
  }
}'
```

## Actions (17)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains by AdSense ID](actions/list-domains-by-adsense-id.md) | read | Finds domains in Host.io by AdSense ID. |
| [List Domains by ASN](actions/list-domains-by-asn.md) | read | Finds domains in Host.io by ASN. |
| [List Domains by Backlink Target](actions/list-domains-by-backlink-target.md) | read | Finds domains in Host.io by backlink target. |
| [List Domains by Email Address](actions/list-domains-by-email-address.md) | read | Finds domains in Host.io by email address. |
| [List Domains by Facebook Handle](actions/list-domains-by-facebook-handle.md) | read | Finds domains in Host.io by Facebook handle. |
| [List Domains by Google Analytics ID](actions/list-domains-by-google-analytics-id.md) | read | Finds domains in Host.io by Google Analytics ID. |
| [List Domains by Google Tag Manager ID](actions/list-domains-by-google-tag-manager-id.md) | read | Finds domains in Host.io by Google Tag Manager ID. |
| [List Domains by Instagram Handle](actions/list-domains-by-instagram-handle.md) | read | Finds domains in Host.io by Instagram handle. |
| [List Domains by IP Address](actions/list-domains-by-ip-address.md) | read | Finds domains in Host.io by IP address. |
| [List Domains by Mail Server](actions/list-domains-by-mail-server.md) | read | Finds domains in Host.io by mail server. |
| [List Domains by Name Server](actions/list-domains-by-name-server.md) | read | Finds domains in Host.io by name server. |
| [List Domains by Redirect Target](actions/list-domains-by-redirect-target.md) | read | Finds domains in Host.io by redirect target. |
| [List Domains by Twitter Handle](actions/list-domains-by-twitter-handle.md) | read | Finds domains in Host.io by Twitter handle. |

### Domain Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Full Details](actions/get-domain-full-details.md) | read | Retrieves full domain details from Host.io. |

### Domain Dns Records

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain DNS Records](actions/get-domain-dns-records.md) | read | Retrieves DNS records for a domain from Host.io. |

### Domain Web Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Web Metadata](actions/get-domain-web-metadata.md) | read | Retrieves web metadata for a domain from Host.io. |

### Related Domain Counts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Related Domain Counts](actions/get-related-domain-counts.md) | read | Retrieves related domain counts from Host.io. |

