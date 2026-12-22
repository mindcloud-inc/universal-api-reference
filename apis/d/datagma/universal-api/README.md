# <img src="https://images.mindcloud.co/apps/icons/datagma_1775059351993.png" alt="Datagma logo" width="28" height="28"> Datagma: Universal API

Datagma enriches B2B people and company data, finds verified work emails and phone numbers, detects job changes, and resolves Twitter identities from contact data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/datagma/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://datagma.com
- **Vendor API docs:** https://datagmaapi.readme.io/reference/getting-started-with-your-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit](actions/get-credit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datagma/actions/get-credit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich a person or a company](actions/enrich-a-person-or-a-company.md) | read | Retrieves person or company enrichment data from Datagma. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Find People](actions/find-people.md) | read | Finds people in Datagma by company and job title. |
| [Search By Email (outside EU)](actions/search-by-email-outside-eu.md) | read | Finds contacts in Datagma by email outside the EU. |
| [Search By Phone Numbers](actions/search-by-phone-numbers.md) | read | Finds contacts in Datagma by phone number. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Find Work Verified Email](actions/find-work-verified-email.md) | read | Finds a verified work email in Datagma. |

### Employments

| Action | Operation | Description |
| --- | --- | --- |
| [Job Change Detection](actions/job-change-detection.md) | read | Retrieves job change details from Datagma. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit](actions/get-credit.md) | read | Retrieves account credit details from Datagma. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Search Phone Numbers](actions/search-phone-numbers.md) | read | Finds phone numbers in Datagma by email or profile. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Twitter By Email](actions/get-twitter-by-email.md) | read | Retrieves Twitter profile data from Datagma by email. |
| [Get Twitter By Username](actions/get-twitter-by-username.md) | read | Retrieves Twitter profile data from Datagma by username. |

