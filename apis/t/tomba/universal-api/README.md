# <img src="https://images.mindcloud.co/apps/icons/tomba_1774362579643.png" alt="Tomba logo" width="28" height="28"> Tomba: Universal API

Find, verify, and enrich professional contact and company data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tomba/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tomba.io
- **Vendor API docs:** https://docs.tomba.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomba/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves the current account from Tomba. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Find Company](actions/find-company.md) | read | Retrieves company enrichment data from Tomba. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Tomba by search filters. |
| [Similar Domains](actions/similar-domains.md) | read | Finds similar domains in Tomba. |
| [Technology](actions/technology.md) | read | Retrieves company technology data from Tomba. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Domain Status](actions/domain-status.md) | read | Retrieves the status of a domain in Tomba. |
| [Email Count](actions/email-count.md) | read | Retrieves the email count for a company in Tomba. |
| [Email Format](actions/email-format.md) | read | Retrieves email format details for a company in Tomba. |
| [Get Domain Suggestions](actions/get-domain-suggestions.md) | read | Finds domain suggestions in Tomba. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Author Finder](actions/author-finder.md) | read | Finds author contact details in Tomba. |
| [Domain Search](actions/domain-search.md) | read | Finds contacts in Tomba by domain. |
| [Email Enrichment](actions/email-enrichment.md) | read | Retrieves contact enrichment data from Tomba. |
| [Email Finder](actions/email-finder.md) | read | Finds a contact email in Tomba. |
| [Email Sources](actions/email-sources.md) | read | Retrieves email sources from Tomba. |
| [Email Verifier](actions/email-verifier.md) | read | Verifies an email address in Tomba. |
| [LinkedIn Finder](actions/linked-in-finder.md) | read | Finds contact details from LinkedIn in Tomba. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Combined Enrichment](actions/combined-enrichment.md) | read | Retrieves combined enrichment data from Tomba. |
| [Find Person](actions/find-person.md) | read | Retrieves person enrichment data from Tomba. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Tomba. |

### Lead List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Lists](actions/list-lead-lists.md) | read | Retrieves lead lists from Tomba. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Location](actions/location.md) | read | Retrieves location data from Tomba. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Phone Finder](actions/phone-finder.md) | read | Finds a phone number in Tomba. |
| [Phone Validator](actions/phone-validator.md) | read | Validates a phone number in Tomba. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve API Usage](actions/retrieve-api-usage.md) | read | Retrieves API usage details from Tomba. |

