# <img src="https://images.mindcloud.co/apps/icons/open-fec_1777644135628.png" alt="OpenFEC logo" width="28" height="28"> OpenFEC: Universal API

Explore Federal Election Commission campaign finance data, including candidates, committees, filings, receipts, disbursements, reports, elections, and legal records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openFEC/latest
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fec.gov/
- **Vendor API docs:** https://api.open.fec.gov/developers/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Candidates](actions/list-candidates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFEC/actions/list-candidates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (28)

### Calendar Date

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Dates](actions/list-calendar-dates.md) | read | Retrieves calendar dates from OpenFEC. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candidate](actions/get-candidate.md) | read | Retrieves a candidate from OpenFEC. |
| [List Candidates](actions/list-candidates.md) | read | Retrieves a list of candidates from OpenFEC. |

### Candidate Filing

| Action | Operation | Description |
| --- | --- | --- |
| [List Candidate Filings](actions/list-candidate-filings.md) | read | Retrieves a candidate's filings from OpenFEC. |

### Candidate History

| Action | Operation | Description |
| --- | --- | --- |
| [List Candidate History](actions/list-candidate-history.md) | read | Retrieves a candidate's history from OpenFEC. |

### Candidate Name Result

| Action | Operation | Description |
| --- | --- | --- |
| [Find Candidate Names](actions/find-candidate-names.md) | read | Finds candidate names in OpenFEC. |

### Candidate Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Candidates](actions/search-candidates.md) | read | Finds candidates in OpenFEC by search terms. |

### Candidate Total

| Action | Operation | Description |
| --- | --- | --- |
| [List Candidate Totals](actions/list-candidate-totals.md) | read | Retrieves a candidate's financial totals from OpenFEC. |

### Committee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Committee](actions/get-committee.md) | read | Retrieves a committee from OpenFEC. |
| [List Committees](actions/list-committees.md) | read | Retrieves a list of committees from OpenFEC. |

### Committee History

| Action | Operation | Description |
| --- | --- | --- |
| [List Committee History](actions/list-committee-history.md) | read | Retrieves a committee's history from OpenFEC. |

### Committee Name Result

| Action | Operation | Description |
| --- | --- | --- |
| [Find Committee Names](actions/find-committee-names.md) | read | Finds committee names in OpenFEC. |

### Committee Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Committee Reports](actions/list-committee-reports.md) | read | Retrieves committee reports from OpenFEC. |

### Committee Total

| Action | Operation | Description |
| --- | --- | --- |
| [List Committee Totals](actions/list-committee-totals.md) | read | Retrieves committee financial totals from OpenFEC. |

### Disbursement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Disbursement](actions/get-disbursement.md) | read | Retrieves a disbursement from OpenFEC. |
| [List Disbursements](actions/list-disbursements.md) | read | Retrieves disbursements from OpenFEC. |

### Disbursement Recipient Aggregate

| Action | Operation | Description |
| --- | --- | --- |
| [List Disbursements By Recipient](actions/list-disbursements-by-recipient.md) | read | Retrieves disbursement totals in OpenFEC by recipient. |

### Election

| Action | Operation | Description |
| --- | --- | --- |
| [Search Elections](actions/search-elections.md) | read | Finds elections in OpenFEC by cycle, office, state, or district. |

### Election Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Election Summary](actions/get-election-summary.md) | read | Retrieves an election summary from OpenFEC. |

### Filing

| Action | Operation | Description |
| --- | --- | --- |
| [List Filings](actions/list-filings.md) | read | Retrieves a list of filings from OpenFEC. |

### Independent Expenditure

| Action | Operation | Description |
| --- | --- | --- |
| [List Independent Expenditures](actions/list-independent-expenditures.md) | read | Retrieves independent expenditures from OpenFEC. |

### Itemized Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Itemized Receipt](actions/get-itemized-receipt.md) | read | Retrieves an itemized receipt from OpenFEC. |
| [List Itemized Receipts](actions/list-itemized-receipts.md) | read | Retrieves itemized receipts from OpenFEC. |

### Legal Document

| Action | Operation | Description |
| --- | --- | --- |
| [Search Legal Documents](actions/search-legal-documents.md) | read | Finds legal documents in OpenFEC by search terms. |

### Receipt Employer Aggregate

| Action | Operation | Description |
| --- | --- | --- |
| [List Receipts By Employer](actions/list-receipts-by-employer.md) | read | Retrieves receipt totals in OpenFEC by employer. |

### Receipt Occupation Aggregate

| Action | Operation | Description |
| --- | --- | --- |
| [List Receipts By Occupation](actions/list-receipts-by-occupation.md) | read | Retrieves receipt totals in OpenFEC by occupation. |

### Receipt State Aggregate

| Action | Operation | Description |
| --- | --- | --- |
| [List Receipts By State](actions/list-receipts-by-state.md) | read | Retrieves receipt totals in OpenFEC by state. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports By Entity Type](actions/list-reports-by-entity-type.md) | read | Retrieves reports in OpenFEC by entity type. |

