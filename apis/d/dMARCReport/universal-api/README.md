# <img src="https://images.mindcloud.co/apps/icons/dmarc-report-icon-filled-256_1776709742903.png" alt="DMARC Report logo" width="28" height="28"> DMARC Report: Universal API

DMARC Report lets teams monitor DMARC, forensic, MTA-STS, domain, account, and Postmaster reporting data through the DMARC Report API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dMARCReport/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dmarcreport.com/
- **Vendor API docs:** https://docs.dmarcreport.com/api/2.0.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accessible accounts from DMARC Report. |

### Account Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Domain](actions/create-account-domain.md) | create | Creates a domain account in DMARC Report. |
| [Delete Account Domain](actions/delete-account-domain.md) | delete | Deletes a domain account from DMARC Report. |
| [Get Account Domain](actions/get-account-domain.md) | read | Retrieves a domain account from DMARC Report. |
| [List Account Domains](actions/list-account-domains.md) | read | Retrieves domain accounts from a DMARC Report account. |

### Aggregate Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregate Report](actions/get-aggregate-report.md) | read | Retrieves an aggregate report from DMARC Report. |
| [List Aggregate Reports](actions/list-aggregate-reports.md) | read | Retrieves aggregate reports from DMARC Report. |

### Aggregate Report Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregate Report Records](actions/get-aggregate-report-records.md) | read | Retrieves aggregate report records from DMARC Report. |

### Dmarc Record

| Action | Operation | Description |
| --- | --- | --- |
| [Generate DMARC Record](actions/generate-dmarc-record.md) | create | Generates a DMARC record for a domain in DMARC Report. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a domain in a DMARC Report account. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes a domain from DMARC Report. |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from DMARC Report. |
| [List All Domains](actions/list-all-domains.md) | read | Retrieves all domains from DMARC Report. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from a DMARC Report account. |
| [Update Domain](actions/update-domain.md) | update | Updates an existing domain in DMARC Report. |

### Forensic Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forensic Report](actions/get-forensic-report.md) | read | Retrieves a forensic report from DMARC Report. |
| [List Forensic Reports](actions/list-forensic-reports.md) | read | Retrieves forensic reports from DMARC Report. |

### Hosted Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hosted Services](actions/get-hosted-services.md) | read | Retrieves hosted service status for a domain in DMARC Report. |

### Mta-sts Failure Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List MTA-STS Failure Details](actions/list-mta-sts-failure-details.md) | read | Retrieves MTA-STS failure details from DMARC Report. |

### Mta-sts Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get MTA-STS Report](actions/get-mta-sts-report.md) | read | Retrieves an MTA-STS report from DMARC Report. |
| [List MTA-STS Reports](actions/list-mta-sts-reports.md) | read | Retrieves MTA-STS reports from DMARC Report. |

### Postmaster Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Connected Postmaster Accounts](actions/list-connected-postmaster-accounts.md) | read | Retrieves connected postmaster accounts from DMARC Report. |

### Postmaster Account Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Postmaster Account Record](actions/get-postmaster-account-record.md) | read | Retrieves a postmaster account record from DMARC Report. |
| [List Postmaster Account Records](actions/list-postmaster-account-records.md) | read | Retrieves postmaster account records from DMARC Report. |

