# <img src="https://images.mindcloud.co/apps/icons/bedrijfsdatanl_1774974115483.png" alt="Bedrijfsdata.nl logo" width="28" height="28"> Bedrijfsdata.nl: Universal API

Search, enrich, validate, and retrieve Dutch company and business-related data from Bedrijfsdata.nl.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bedrijfsdatanl/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developers.bedrijfsdata.nl
- **Vendor API docs:** https://www.postman.com/bedrijfsdatanl/bedrijfsdata-nl-api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Password Exposure](actions/check-password-exposure.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/check-password-exposure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Geocode Address](actions/geocode-address.md) | read |  |
| [Lookup BAG Address](actions/lookup-bag-address.md) | read |  |
| [Lookup Postcode](actions/lookup-postcode.md) | read |  |

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [Find Company News](actions/find-company-news.md) | read |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Property Details](actions/lookup-property-details.md) | read |  |

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Validate BIC](actions/validate-bic.md) | read |  |
| [Validate IBAN](actions/validate-iban.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Company](actions/enrich-company.md) | read |  |
| [Find Companies At Shared Address](actions/find-companies-at-shared-address.md) | read |  |
| [Get Corporate Family](actions/get-corporate-family.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Lookup Company By Domain](actions/lookup-company-by-domain.md) | read |  |
| [Lookup Company By KVK](actions/lookup-company-by-kvk.md) | read |  |
| [Research Company](actions/research-company.md) | read |  |
| [Suggest Companies](actions/suggest-companies.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Find Company People](actions/find-company-people.md) | read |  |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Rank Metrics](actions/get-site-rank-metrics.md) | read |  |
| [Get Web Rank Summary](actions/get-web-rank-summary.md) | read |  |
| [Lookup DNS Data](actions/lookup-dns-data.md) | read |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read |  |

### Exchange Rates

| Action | Operation | Description |
| --- | --- | --- |
| [List Currency Rates](actions/list-currency-rates.md) | read |  |

### Job Postings

| Action | Operation | Description |
| --- | --- | --- |
| [Find Company Vacancies](actions/find-company-vacancies.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup City Data](actions/lookup-city-data.md) | read |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup LEI](actions/lookup-lei.md) | read |  |
| [Validate VAT Number](actions/validate-vat-number.md) | read |  |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Page By URL](actions/lookup-page-by-url.md) | read |  |
| [Search Web Pages](actions/search-web-pages.md) | read |  |
| [Validate Website URL](actions/validate-website-url.md) | read |  |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Phone](actions/validate-phone.md) | read |  |

### Request For Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Search Tenders](actions/search-tenders.md) | read |  |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Check Password Exposure](actions/check-password-exposure.md) | read |  |

