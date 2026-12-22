# <img src="https://images.mindcloud.co/apps/icons/court-drive_1775572288990.png" alt="Court Drive logo" width="28" height="28"> Court Drive: Universal API

Search PACER cases and retrieve dockets, claims, and parties

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/courtDrive/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.courtapi.com
- **Vendor API docs:** https://www.courtapi.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List PACER Courts](actions/list-pacer-courts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/list-pacer-courts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Async Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Request Progress](actions/get-async-request-progress.md) | read |  |

### Async Task Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Request Results](actions/get-async-request-results.md) | read |  |

### Attorney

| Action | Operation | Description |
| --- | --- | --- |
| [List Case Attorneys](actions/list-case-attorneys.md) | read |  |

### Case

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case Root Menu](actions/get-case-root-menu.md) | read |  |
| [Get Case Root Menu by UUID](actions/get-case-root-menu-by-uuid.md) | read |  |
| [Search Bankruptcy Court Cases](actions/search-bankruptcy-court-cases.md) | read |  |
| [Search Court Cases](actions/search-court-cases.md) | read |  |
| [Search Court Cases by Number](actions/search-court-cases-by-number.md) | read |  |
| [Search District Court Cases](actions/search-district-court-cases.md) | read |  |
| [Search PACER Case by Number](actions/search-pacer-case-by-number.md) | read |  |
| [Search PACER Cases by Case Title or Party Name](actions/search-pacer-cases-by-case-title-or-party-name.md) | read |  |

### Case Header

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case Headers](actions/get-case-headers.md) | read |  |

### Case History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case History](actions/get-case-history.md) | read |  |

### Case Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case Summary](actions/get-case-summary.md) | read |  |

### Claim

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case Claim](actions/get-case-claim.md) | read |  |
| [List Case Claims](actions/list-case-claims.md) | read |  |

### Court

| Action | Operation | Description |
| --- | --- | --- |
| [Get PACER Court Details](actions/get-pacer-court-details.md) | read |  |
| [List PACER Courts](actions/list-pacer-courts.md) | read |  |

### Creditor

| Action | Operation | Description |
| --- | --- | --- |
| [List Case Creditors](actions/list-case-creditors.md) | read |  |

### Docket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case Docket Entry](actions/get-case-docket-entry.md) | read |  |
| [List Case Dockets](actions/list-case-dockets.md) | read |  |

### Filer

| Action | Operation | Description |
| --- | --- | --- |
| [List Case Filers](actions/list-case-filers.md) | read |  |

### Ncl Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search PACER NCL All Courts Cases](actions/search-pacer-ncl-all-courts-cases.md) | read |  |
| [Search PACER NCL Bankruptcy Cases](actions/search-pacer-ncl-bankruptcy-cases.md) | read |  |
| [Search PACER NCL Civil Cases](actions/search-pacer-ncl-civil-cases.md) | read |  |

### Ncl Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get PACER NCL All Courts Results](actions/get-pacer-ncl-all-courts-results.md) | read |  |
| [Get PACER NCL Bankruptcy Results](actions/get-pacer-ncl-bankruptcy-results.md) | read |  |
| [Get PACER NCL Civil Results](actions/get-pacer-ncl-civil-results.md) | read |  |

### Pacer Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Delete PACER Credentials](actions/delete-pacer-credentials.md) | delete |  |
| [Get PACER Credentials](actions/get-pacer-credentials.md) | read |  |
| [Set PACER Credentials](actions/set-pacer-credentials.md) | update |  |

### Pacer Credential Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate PACER Credentials](actions/validate-pacer-credentials.md) | read |  |

### Pacer Filer Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check PACER Account Filer Status](actions/check-pacer-account-filer-status.md) | read |  |

### Party

| Action | Operation | Description |
| --- | --- | --- |
| [List Case Parties](actions/list-case-parties.md) | read |  |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [Get PACER Region](actions/get-pacer-region.md) | read |  |
| [List PACER Regions](actions/list-pacer-regions.md) | read |  |

### Trustee

| Action | Operation | Description |
| --- | --- | --- |
| [List Case Trustees](actions/list-case-trustees.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

