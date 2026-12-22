# <img src="https://images.mindcloud.co/apps/icons/bunny_1777387518616.png" alt="BunnyCDN logo" width="28" height="28"> BunnyCDN: Universal API

Manage bunny.net account resources including pull zones, storage zones, DNS zones, stream video libraries, billing, search, statistics, and cache purge operations through the Bunny core API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bunnyCDN/latest
- **Category:** IT Operations / DevOps
- **Actions:** 87
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bunny.net
- **Vendor API docs:** https://docs.bunny.net/reference/bunnynet-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Pull Zones](actions/list-pull-zones.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/list-pull-zones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (87)

### Affiliate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Affiliate Details](actions/get-affiliate-details.md) | read | Retrieves affiliate program details from BunnyCDN. |

### Api Keys

| Action | Operation | Description |
| --- | --- | --- |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves account API keys from BunnyCDN. |

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Audit Log](actions/get-user-audit-log.md) | read | Retrieves BunnyCDN user audit log entries. |

### Billing

| Action | Operation | Description |
| --- | --- | --- |
| [Download Payment Request Invoice PDF](actions/download-payment-request-invoice-pdf.md) | read | Retrieves a BunnyCDN payment request invoice PDF. |
| [Get Billing Details](actions/get-billing-details.md) | read | Retrieves detailed billing information from BunnyCDN. |
| [Get Billing Summary Document](actions/get-billing-summary-document.md) | read | Retrieves a BunnyCDN billing summary PDF. |
| [Get Pending Payment Requests](actions/get-pending-payment-requests.md) | read | Retrieves pending payment requests from BunnyCDN. |

### Billing Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Summary](actions/get-billing-summary.md) | read | Retrieves billing summary data from BunnyCDN. |

### Countries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country List](actions/get-country-list.md) | read | Retrieves the country list from BunnyCDN. |

### Dns Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Add DNS Record](actions/add-dns-record.md) | create | Creates a new DNS record in BunnyCDN. |
| [Add DNS Zone](actions/add-dns-zone.md) | create | Creates a new DNS zone in BunnyCDN. |
| [Check DNS Zone Availability](actions/check-dns-zone-availability.md) | create | Checks DNS zone availability in BunnyCDN. |
| [Delete DNS Record](actions/delete-dns-record.md) | delete | Deletes an existing DNS record from BunnyCDN. |
| [Delete DNS Zone](actions/delete-dns-zone.md) | delete | Deletes an existing DNS zone from BunnyCDN. |
| [Disable DNSSEC](actions/disable-dnssec.md) | delete | Disables DNSSEC for a BunnyCDN DNS zone. |
| [Enable DNSSEC](actions/enable-dnssec.md) | update | Enables DNSSEC for a BunnyCDN DNS zone. |
| [Export DNS Zone](actions/export-dns-zone.md) | read | Retrieves a DNS zone export from BunnyCDN. |
| [Get DNS Query Statistics](actions/get-dns-query-statistics.md) | read | Retrieves DNS query statistics from BunnyCDN. |
| [Get DNS Record Scan Result](actions/get-dns-record-scan-result.md) | read | Retrieves DNS record scan results from BunnyCDN. |
| [Get DNS Zone](actions/get-dns-zone.md) | read | Retrieves a DNS zone from BunnyCDN by ID. |
| [Import DNS Records](actions/import-dns-records.md) | create | Imports DNS records into BunnyCDN DNS zones. |
| [Issue Wildcard Certificate](actions/issue-wildcard-certificate.md) | create | Issues a wildcard certificate for a BunnyCDN DNS zone. |
| [List DNS Zones](actions/list-dns-zones.md) | read | Retrieves all DNS zones from BunnyCDN. |
| [Trigger DNS Record Scan](actions/trigger-dns-record-scan.md) | create | Triggers a DNS record scan in BunnyCDN. |
| [Update DNS Record](actions/update-dns-record.md) | update | Updates an existing DNS record in BunnyCDN. |
| [Update DNS Zone](actions/update-dns-zone.md) | update | Updates an existing DNS zone in BunnyCDN. |

### Pull Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Certificate](actions/add-custom-certificate.md) | create | Adds a custom certificate to a BunnyCDN pull zone. |
| [Add Custom Hostname](actions/add-custom-hostname.md) | create | Adds a custom hostname to a BunnyCDN pull zone. |
| [Add Or Update Edge Rule](actions/add-or-update-edge-rule.md) | update | Adds or updates an edge rule in BunnyCDN. |
| [Add Pull Zone](actions/add-pull-zone.md) | create | Creates a new pull zone in BunnyCDN. |
| [Add Pull Zone Allowed Referer](actions/add-pull-zone-allowed-referer.md) | create | Adds an allowed referer to a BunnyCDN pull zone. |
| [Add Pull Zone Blocked IP](actions/add-pull-zone-blocked-ip.md) | create | Adds a blocked IP to a BunnyCDN pull zone. |
| [Add Pull Zone Blocked Referer](actions/add-pull-zone-blocked-referer.md) | create | Adds a blocked referer to a BunnyCDN pull zone. |
| [Change Hostname Private Key Type](actions/change-hostname-private-key-type.md) | update | Updates a BunnyCDN hostname private key type. |
| [Check Pull Zone Availability](actions/check-pull-zone-availability.md) | create | Checks pull zone availability in BunnyCDN. |
| [Delete Edge Rule](actions/delete-edge-rule.md) | delete | Deletes an edge rule from a BunnyCDN pull zone. |
| [Delete Pull Zone](actions/delete-pull-zone.md) | delete | Deletes an existing pull zone from BunnyCDN. |
| [Get Optimizer Statistics](actions/get-optimizer-statistics.md) | read | Retrieves optimizer usage statistics from BunnyCDN. |
| [Get Origin Shield Queue Statistics](actions/get-origin-shield-queue-statistics.md) | read | Retrieves origin shield queue statistics from BunnyCDN. |
| [Get Pull Zone](actions/get-pull-zone.md) | read | Retrieves a pull zone from BunnyCDN by ID. |
| [Get SafeHop Statistics](actions/get-safe-hop-statistics.md) | read | Retrieves SafeHop traffic statistics from BunnyCDN. |
| [List Pull Zones](actions/list-pull-zones.md) | read | Retrieves all pull zones from BunnyCDN. |
| [Load Free Certificate](actions/load-free-certificate.md) | read | Loads a free certificate in BunnyCDN. |
| [Purge Cache](actions/purge-cache.md) | create | Purges cached content from a BunnyCDN pull zone. |
| [Remove Certificate](actions/remove-certificate.md) | delete | Removes a certificate from a BunnyCDN pull zone. |
| [Remove Custom Hostname](actions/remove-custom-hostname.md) | delete | Removes a custom hostname from a BunnyCDN pull zone. |
| [Remove Pull Zone Allowed Referer](actions/remove-pull-zone-allowed-referer.md) | update | Removes an allowed referer from a BunnyCDN pull zone. |
| [Remove Pull Zone Blocked IP](actions/remove-pull-zone-blocked-ip.md) | update | Removes a blocked IP from a BunnyCDN pull zone. |
| [Remove Pull Zone Blocked Referer](actions/remove-pull-zone-blocked-referer.md) | update | Removes a blocked referer from a BunnyCDN pull zone. |
| [Reset Token Key](actions/reset-token-key.md) | update | Resets a BunnyCDN pull zone token key. |
| [Set Edge Rule Enabled](actions/set-edge-rule-enabled.md) | update | Updates an edge rule's enabled status in BunnyCDN. |
| [Set Force SSL](actions/set-force-ssl.md) | update | Updates force SSL settings for a BunnyCDN pull zone. |
| [Update Pull Zone](actions/update-pull-zone.md) | update | Updates an existing pull zone in BunnyCDN. |

### Purge

| Action | Operation | Description |
| --- | --- | --- |
| [Purge URL](actions/purge-url.md) | create | Purges a URL from the BunnyCDN cache. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [Get Region List](actions/get-region-list.md) | read | Retrieves the region list from BunnyCDN. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Global Search](actions/global-search.md) | read | Searches BunnyCDN resources by search term. |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statistics](actions/get-statistics.md) | read | Retrieves account usage statistics from BunnyCDN. |

### Storage Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Add Storage Zone](actions/add-storage-zone.md) | create | Creates a new storage zone in BunnyCDN. |
| [Check Storage Zone Availability](actions/check-storage-zone-availability.md) | create | Checks storage zone availability in BunnyCDN. |
| [Delete Storage Zone](actions/delete-storage-zone.md) | delete | Deletes an existing storage zone from BunnyCDN. |
| [Get Storage Zone](actions/get-storage-zone.md) | read | Retrieves a storage zone from BunnyCDN by ID. |
| [Get Storage Zone Statistics](actions/get-storage-zone-statistics.md) | read | Retrieves storage zone statistics from BunnyCDN. |
| [List Storage Zones](actions/list-storage-zones.md) | read | Retrieves all storage zones from BunnyCDN. |
| [Reset Storage Zone Password](actions/reset-storage-zone-password.md) | update | Resets a BunnyCDN storage zone password. |
| [Reset Storage Zone Read Only Password](actions/reset-storage-zone-read-only-password.md) | update | Resets a BunnyCDN storage zone read-only password. |
| [Update Storage Zone](actions/update-storage-zone.md) | update | Updates an existing storage zone in BunnyCDN. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Close Account](actions/close-account.md) | create | Closes the current BunnyCDN user account. |

### Video Library

| Action | Operation | Description |
| --- | --- | --- |
| [Add Live Thumbnail](actions/add-live-thumbnail.md) | create | Adds a live thumbnail to a BunnyCDN video library. |
| [Add Live Watermark](actions/add-live-watermark.md) | create | Adds a live watermark to a BunnyCDN video library. |
| [Add Video Library](actions/add-video-library.md) | create | Creates a new video library in BunnyCDN. |
| [Add Video Library Allowed Referer](actions/add-video-library-allowed-referer.md) | create | Adds an allowed referer to a BunnyCDN video library. |
| [Add Video Library Blocked Referer](actions/add-video-library-blocked-referer.md) | create | Adds a blocked referer to a BunnyCDN video library. |
| [Add Video Library Watermark](actions/add-video-library-watermark.md) | create | Adds a watermark to a BunnyCDN video library. |
| [Delete Live Thumbnail](actions/delete-live-thumbnail.md) | delete | Deletes a live thumbnail from a BunnyCDN video library. |
| [Delete Live Watermark](actions/delete-live-watermark.md) | delete | Deletes a live watermark from a BunnyCDN video library. |
| [Delete Video Library](actions/delete-video-library.md) | delete | Deletes an existing video library from BunnyCDN. |
| [Delete Video Library Watermark](actions/delete-video-library-watermark.md) | delete | Deletes a watermark from a BunnyCDN video library. |
| [Get Video Library](actions/get-video-library.md) | read | Retrieves a video library from BunnyCDN by ID. |
| [Get Video Library DRM Statistics](actions/get-video-library-drm-statistics.md) | read | Retrieves video library DRM statistics from BunnyCDN. |
| [Get Video Library Languages](actions/get-video-library-languages.md) | read | Retrieves video library languages from BunnyCDN. |
| [Get Video Library Transcribing Statistics](actions/get-video-library-transcribing-statistics.md) | read | Retrieves video library transcribing statistics from BunnyCDN. |
| [List Video Libraries](actions/list-video-libraries.md) | read | Retrieves all video libraries from BunnyCDN. |
| [Remove Video Library Allowed Referer](actions/remove-video-library-allowed-referer.md) | update | Removes an allowed referer from a BunnyCDN video library. |
| [Remove Video Library Blocked Referer](actions/remove-video-library-blocked-referer.md) | update | Removes a blocked referer from a BunnyCDN video library. |
| [Reset Video Library API Key](actions/reset-video-library-api-key.md) | update | Resets a BunnyCDN video library API key. |
| [Reset Video Library Read Only API Key](actions/reset-video-library-read-only-api-key.md) | update | Resets a BunnyCDN video library read-only API key. |
| [Update Video Library](actions/update-video-library.md) | update | Updates an existing video library in BunnyCDN. |

