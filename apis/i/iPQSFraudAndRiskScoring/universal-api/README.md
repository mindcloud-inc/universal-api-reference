# IPQS Fraud and Risk Scoring: Universal API

IPQS Fraud and Risk Scoring provides API-based fraud prevention, risk scoring, and validation tools for IP addresses, email addresses, phone numbers, URLs, devices, and related account intelligence.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iPQSFraudAndRiskScoring/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ipqualityscore.com/
- **Vendor API docs:** https://www.ipqualityscore.com/documentation/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Countries](actions/list-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPQSFraudAndRiskScoring/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account Credit Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Credit Usage](actions/get-account-credit-usage.md) | read | Retrieves account credit usage details from IPQS. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves country codes and names from IPQS. |

### Device Fingerprint Postback

| Action | Operation | Description |
| --- | --- | --- |
| [Update Device Fingerprint Postback](actions/update-device-fingerprint-postback.md) | update | Updates device fingerprint postback data in IPQS. |

### Device Fingerprint Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Fingerprint Result](actions/get-device-fingerprint-result.md) | read | Retrieves device fingerprint verification results from IPQS. |

### Device Tracker Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Device Tracker Requests](actions/list-device-tracker-requests.md) | read | Retrieves previous device fingerprint requests from IPQS. |

### Email Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Requests](actions/list-email-requests.md) | read | Retrieves previous email validation requests from IPQS. |

### Email Request Postback

| Action | Operation | Description |
| --- | --- | --- |
| [Update Email Request Postback](actions/update-email-request-postback.md) | update | Updates email validation request postback data in IPQS. |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Retrieves email validation and fraud data from IPQS. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get CSV Status And Download Links](actions/get-csv-status-and-download-links.md) | read | Retrieves CSV processing status and download links from IPQS. |
| [List CSV Uploads](actions/list-csv-uploads.md) | read | Retrieves uploaded CSV jobs from IPQS. |
| [Lookup Malware Scan](actions/lookup-malware-scan.md) | read | Retrieves malware scan results from IPQS. |
| [Scan Malware File](actions/scan-malware-file.md) | create | Creates a malware scan for a file with IPQS. |
| [Scan Malware URL](actions/scan-malware-url.md) | create | Creates a malware scan for a URL with IPQS. |
| [Upload Bulk Email CSV](actions/upload-bulk-email-csv.md) | create | Uploads a bulk email validation CSV to IPQS. |
| [Upload Bulk IP CSV](actions/upload-bulk-ip-csv.md) | create | Uploads a bulk IP validation CSV to IPQS. |
| [Upload Bulk Phone CSV](actions/upload-bulk-phone-csv.md) | create | Uploads a bulk phone validation CSV to IPQS. |
| [Upload Bulk URL CSV](actions/upload-bulk-url-csv.md) | create | Uploads a bulk URL scan CSV to IPQS. |

### Fraud Report

| Action | Operation | Description |
| --- | --- | --- |
| [Report Fraudulent Email](actions/report-fraudulent-email.md) | create | Reports a fraudulent email address to IPQS. |
| [Report Fraudulent IP](actions/report-fraudulent-ip.md) | create | Reports a fraudulent IP address to IPQS. |
| [Report Fraudulent Phone](actions/report-fraudulent-phone.md) | create | Reports a fraudulent phone number to IPQS. |
| [Report Fraudulent Request](actions/report-fraudulent-request.md) | create | Reports a fraudulent event to IPQS. |

### Ip Risk Score

| Action | Operation | Description |
| --- | --- | --- |
| [Score IP Address](actions/score-ip-address.md) | read | Retrieves IP fraud and proxy risk details from IPQS. |

### Leaked Credential Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Leaked Email And Password](actions/search-leaked-email-and-password.md) | read | Retrieves dark web leak matches for an email-password pair from IPQS. |

### Leaked Email Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Leaked Email](actions/search-leaked-email.md) | read | Retrieves dark web leak matches for an email from IPQS. |

### Leaked Password Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Leaked Password](actions/search-leaked-password.md) | read | Retrieves dark web leak matches for a password from IPQS. |

### Leaked Username Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Leaked Username](actions/search-leaked-username.md) | read | Retrieves dark web leak matches for a username from IPQS. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Allowlist Entry](actions/create-allowlist-entry.md) | create | Creates a new allowlist entry in IPQS. |
| [Create Blocklist Entry](actions/create-blocklist-entry.md) | create | Creates a new blocklist entry in IPQS. |
| [Delete Allowlist Entry](actions/delete-allowlist-entry.md) | delete | Deletes an existing allowlist entry from IPQS. |
| [Delete Blocklist Entry](actions/delete-blocklist-entry.md) | delete | Deletes an existing blocklist entry from IPQS. |
| [List Allowlist Entries](actions/list-allowlist-entries.md) | read | Retrieves current allowlist entries from IPQS. |
| [List Blocklist Entries](actions/list-blocklist-entries.md) | read | Retrieves current blocklist entries from IPQS. |

### Login History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Login History](actions/get-login-history.md) | read | Retrieves account login history from IPQS. |

### Mobile Tracker Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Mobile Tracker Requests](actions/list-mobile-tracker-requests.md) | read | Retrieves previous mobile tracker requests from IPQS. |

### Phone Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Phone Number](actions/validate-phone-number.md) | read | Retrieves phone validation and carrier details from IPQS. |

### Proxy Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Proxy Requests](actions/list-proxy-requests.md) | read | Retrieves previous proxy detection requests from IPQS. |

### Proxy Request Postback

| Action | Operation | Description |
| --- | --- | --- |
| [Update Proxy Request Postback](actions/update-proxy-request-postback.md) | update | Updates proxy detection request postback data in IPQS. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Fingerprint Stats](actions/get-device-fingerprint-stats.md) | read | Retrieves device fingerprint statistics from IPQS. |

### Transaction Risk Score

| Action | Operation | Description |
| --- | --- | --- |
| [Score IP Transaction](actions/score-ip-transaction.md) | read | Retrieves transaction risk scoring for an IP from IPQS. |

### Url Risk Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Scan URL Or Domain](actions/scan-url-or-domain.md) | read | Retrieves malicious URL scan results from IPQS. |

