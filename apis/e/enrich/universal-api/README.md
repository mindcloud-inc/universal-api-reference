# <img src="https://images.mindcloud.co/apps/icons/images-15_1774634557037.png" alt="Enrich.so logo" width="28" height="28"> Enrich.so: Universal API

Enrich API integration for enriching and validating contact, lead, company, phone, wallet, and team data through the official v3 REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/enrich/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.enrich.so/
- **Vendor API docs:** https://doc.enrich.so/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Check Daily Scraping Limit](actions/check-daily-scraping-limit.md) | read | Retrieves daily scraping limits from Enrich.so. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest Company Names](actions/suggest-company-names.md) | read | Finds company name suggestions in Enrich.so. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Find a Professional Email](actions/find-professional-email.md) | read | Finds a professional email in Enrich.so. |
| [Get Batch Finder Results](actions/get-batch-finder-results.md) | read | Retrieves batch email finder results from Enrich.so. |
| [Get Batch Validation Results](actions/get-batch-validation-results.md) | read | Retrieves batch email validation results from Enrich.so. |
| [Get Bulk Lookup Results](actions/get-bulk-lookup-results.md) | read | Retrieves bulk profile lookup results from Enrich.so. |
| [Validate a Single Email](actions/validate-single-email.md) | read | Validates an email address in Enrich.so. |

### Credit Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves credit balance from Enrich.so. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Find Employees At A Company](actions/find-employees-at-company.md) | read | Finds company employees in Enrich.so by LinkedIn URL. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [List Pending Invitations](actions/list-pending-invitations.md) | read | Retrieves pending team invitations from Enrich.so. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Check Batch Finder Progress](actions/check-batch-finder-progress.md) | read | Retrieves batch email finder progress from Enrich.so. |
| [Check Batch Validation Progress](actions/check-batch-validation-progress.md) | read | Retrieves batch email validation progress from Enrich.so. |
| [Check Bulk Lookup Progress](actions/check-bulk-lookup-progress.md) | read | Retrieves bulk profile lookup progress from Enrich.so. |
| [Check Bulk Phone Lookup Progress](actions/check-bulk-phone-lookup-progress.md) | read | Retrieves bulk phone lookup progress from Enrich.so. |
| [Find Emails in Batch](actions/find-emails-in-batch.md) | create | Creates a batch email finder job in Enrich.so. |
| [Find Phone Numbers in Batch](actions/find-phone-numbers-in-batch.md) | create | Creates a bulk phone lookup job in Enrich.so. |
| [List Reveal Or Enrich Jobs](actions/list-reveal-or-enrich-jobs.md) | read | Retrieves reveal or enrich jobs from Enrich.so. |
| [Look Up Professional Profiles in Batch](actions/look-up-professional-profiles-in-batch.md) | create | Creates a bulk profile lookup job in Enrich.so. |
| [Poll Reveal Or Enrich Job](actions/poll-reveal-or-enrich-job.md) | read | Retrieves reveal or enrich job status from Enrich.so. |
| [Validate Emails in Batch](actions/validate-emails-in-batch.md) | create | Creates a batch email validation job in Enrich.so. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Cascading ICP People Search](actions/cascading-icp-people-search.md) | read | Finds people in Enrich.so by cascading ICP filters. |
| [Count Matching Leads](actions/count-matching-leads.md) | read | Retrieves lead counts from Enrich.so by search filters. |
| [Search Leads](actions/search-leads.md) | read | Finds leads in Enrich.so by search filters. |

### Phone Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Find Phone Numbers](actions/find-phone-numbers.md) | read | Finds phone numbers in Enrich.so by email or profile URL. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Phone Lookup Results](actions/get-bulk-phone-lookup-results.md) | read | Retrieves bulk phone lookup results from Enrich.so. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [List Saved Searches](actions/list-saved-searches.md) | read | Retrieves saved searches from Enrich.so. |

### Reverse Email Append

| Action | Operation | Description |
| --- | --- | --- |
| [Look Up a Professional Profile by Email](actions/look-up-professional-profile-by-email.md) | read | Retrieves a professional profile by email from Enrich.so. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction History](actions/get-transaction-history.md) | read | Retrieves credit transaction history from Enrich.so. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Filter Options](actions/get-filter-options.md) | read | Retrieves lead filter options from Enrich.so. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Enrich.so. |

