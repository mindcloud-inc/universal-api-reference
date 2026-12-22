# <img src="https://images.mindcloud.co/apps/icons/zero-bounce_1773328405541.png" alt="ZeroBounce logo" width="28" height="28"> ZeroBounce: Universal API

ZeroBounce: validate emails, find contacts, score addresses, and run bulk email quality workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zeroBounce/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zerobounce.net
- **Vendor API docs:** https://www.zerobounce.net/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Usage](actions/get-api-usage.md) | read | Retrieves API usage metrics from ZeroBounce by date range. |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves credit balance details from ZeroBounce. |

### Activity Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Data](actions/get-activity-data.md) | read | Retrieves activity data for an email from ZeroBounce. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Find Email](actions/find-email.md) | read | Finds contact emails in ZeroBounce by domain or company. |

### Domain Search

| Action | Operation | Description |
| --- | --- | --- |
| [Domain Search](actions/domain-search.md) | read | Finds company email patterns in ZeroBounce by domain. |

### Domain Search Files

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Domain Search File Status](actions/bulk-domain-search-file-status.md) | read | Retrieves a bulk domain search file status from ZeroBounce. |
| [Bulk Domain Search Get File](actions/bulk-domain-search-get-file.md) | read | Retrieves a bulk domain search file from ZeroBounce. |

### Email Finder Files

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Find Email File Status](actions/bulk-find-email-file-status.md) | read | Retrieves a bulk email finder file status from ZeroBounce. |
| [Bulk Find Email Get File](actions/bulk-find-email-get-file.md) | read | Retrieves a bulk email finder file from ZeroBounce. |

### Evaluated Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evaluated List Status](actions/get-evaluated-list-status.md) | read | Retrieves a list evaluation status from ZeroBounce. |

### Scores

| Action | Operation | Description |
| --- | --- | --- |
| [Score Email](actions/score-email.md) | read | Retrieves an email score from ZeroBounce. |

### Scoring Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scoring File](actions/get-scoring-file.md) | read | Retrieves a bulk scoring file from ZeroBounce. |
| [Get Scoring File Status](actions/get-scoring-file-status.md) | read | Retrieves a bulk scoring file status from ZeroBounce. |

### Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Retrieves email validation details from ZeroBounce. |
| [Validate Email Batch](actions/validate-email-batch.md) | read | Finds email validation results in ZeroBounce by batch request. |

### Validation Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation File](actions/get-validation-file.md) | read | Retrieves a bulk validation file from ZeroBounce. |
| [Get Validation File Status](actions/get-validation-file-status.md) | read | Retrieves a bulk validation file status from ZeroBounce. |

### Validation Filters

| Action | Operation | Description |
| --- | --- | --- |
| [List Validation Filters](actions/list-validation-filters.md) | read | Retrieves custom validation filters from ZeroBounce. |

