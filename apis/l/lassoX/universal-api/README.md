# <img src="https://images.mindcloud.co/apps/icons/lasso-x-icon_1777484391075.jpeg" alt="Lasso X logo" width="28" height="28"> Lasso X: Universal API

Retrieve company, person, production unit, registry, reporting, list, and monitoring data from Lasso X APIs for Danish CVR and related business datasets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lassoX/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lassox.com
- **Vendor API docs:** https://docs.lassox.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Reporting Batches](actions/list-reporting-batches.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reporting-batches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Company Delta

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Delta](actions/list-company-delta.md) | read | Retrieves changed companies from Lasso X since a given date. |

### Creditsafe Rating

| Action | Operation | Description |
| --- | --- | --- |
| [Get CreditSafe Rating](actions/get-creditsafe-rating.md) | read | Retrieves a CreditSafe rating from Lasso X by CVR number. |

### Cvr Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Get CVR Entity](actions/get-cvr-entity.md) | read | Retrieves a CVR entity from Lasso X by Lasso ID. |

### Cvr Entity History

| Action | Operation | Description |
| --- | --- | --- |
| [Get CVR Entity History](actions/get-cvr-entity-history.md) | read | Retrieves CVR entity history from Lasso X by Lasso ID. |

### Cvr Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search CVR](actions/search-cvr.md) | read | Finds CVR companies or people in Lasso X by query. |

### Financial Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Financial Report](actions/analyze-financial-report.md) | read | Retrieves a financial report analysis from Lasso X. |

### Latest Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Report](actions/get-latest-report.md) | read | Retrieves the latest report for a CVR entity from Lasso X. |

### Latest Report Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Download Latest Report PDF](actions/download-latest-report-pdf.md) | read | Retrieves the latest report file for a CVR entity from Lasso X. |

### Network

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network](actions/get-network.md) | read | Retrieves a person's professional network from Lasso X. |

### Paqle Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Paqle Entity](actions/get-paqle-entity.md) | read | Retrieves Paqle entity details from Lasso X by Lasso ID. |

### Paqle News

| Action | Operation | Description |
| --- | --- | --- |
| [List Paqle News](actions/list-paqle-news.md) | read | Retrieves Paqle news for a Lasso X entity. |

### Person Delta

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Delta](actions/list-person-delta.md) | read | Retrieves changed people from Lasso X since a given date. |

### Phone Number Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Phone Number](actions/lookup-phone-number.md) | read | Finds a phone number in Lasso X by number. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers for a Lasso X entity. |

### Production Unit Delta

| Action | Operation | Description |
| --- | --- | --- |
| [List Production Unit Delta](actions/list-production-unit-delta.md) | read | Retrieves changed production units from Lasso X since a given date. |

### Property Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Property Summary](actions/get-property-summary.md) | read | Retrieves a property summary from Lasso X. |

### Related People

| Action | Operation | Description |
| --- | --- | --- |
| [Get Related People](actions/get-related-people.md) | read | Retrieves related people for a CVR entity from Lasso X. |

### Related People History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Related People History](actions/get-related-people-history.md) | read | Retrieves related people history for a CVR entity from Lasso X. |

### Report Delta

| Action | Operation | Description |
| --- | --- | --- |
| [List Report Delta](actions/list-report-delta.md) | read | Retrieves changed reports from Lasso X since a given date. |

### Reporting Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reporting Batch](actions/create-reporting-batch.md) | create | Creates a reporting batch in Lasso X. |
| [Get Reporting Batch](actions/get-reporting-batch.md) | read | Retrieves a reporting batch from Lasso X by ID. |

### Reporting Batch Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Reporting Batch Items](actions/list-reporting-batch-items.md) | read | Retrieves items for a reporting batch from Lasso X. |

### Reporting Batches

| Action | Operation | Description |
| --- | --- | --- |
| [List Reporting Batches](actions/list-reporting-batches.md) | read | Retrieves reporting batches from Lasso X. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves reports for a CVR entity from Lasso X. |

