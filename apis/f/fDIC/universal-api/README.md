# <img src="https://images.mindcloud.co/apps/icons/favicon-api-fdic-gov-48x48_1777483792790.png" alt="FDIC logo" width="28" height="28"> FDIC: Universal API

Access FDIC BankFind Suite public banking data for insured institutions, branch locations, structure history, financials, summary data, failures, Summary of Deposits, and demographics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fDIC/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fdic.gov/resources/data-tools/
- **Vendor API docs:** https://api.fdic.gov/banks/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bank Failures](actions/list-bank-failures.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-bank-failures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Bank Failure

| Action | Operation | Description |
| --- | --- | --- |
| [List Bank Failures](actions/list-bank-failures.md) | read | Retrieves failed bank records from FDIC. |

### Demographics Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Demographics Summary](actions/list-demographics-summary.md) | read | Retrieves demographic banking data from FDIC. |

### Financial Institution

| Action | Operation | Description |
| --- | --- | --- |
| [List Financial Institutions](actions/list-financial-institutions.md) | read | Retrieves financial institutions from FDIC. |

### Historical Aggregate Data

| Action | Operation | Description |
| --- | --- | --- |
| [List Historical Aggregate Data](actions/list-historical-aggregate-data.md) | read | Retrieves historical aggregate banking data from FDIC. |

### Institution Financial

| Action | Operation | Description |
| --- | --- | --- |
| [List Institution Financials](actions/list-institution-financials.md) | read | Retrieves institution financial data from FDIC. |

### Institution Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Institution Locations](actions/list-institution-locations.md) | read | Retrieves institution locations from FDIC. |

### Structure Change Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Structure Change Events](actions/list-structure-change-events.md) | read | Retrieves structure change events from FDIC. |

### Summary Of Deposits

| Action | Operation | Description |
| --- | --- | --- |
| [List Summary Of Deposits](actions/list-summary-of-deposits.md) | read | Retrieves summary of deposits data from FDIC. |

