# <img src="https://images.mindcloud.co/apps/icons/merge_1776093367233.png" alt="Merge logo" width="28" height="28"> Merge: Universal API

Use Merge Unified API endpoints for linked accounts plus HRIS, ATS, Accounting, Ticketing, and CRM data reads.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/merge/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.merge.dev
- **Vendor API docs:** https://docs.merge.dev/merge-unified/unified-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List HRIS Linked Accounts](actions/list-hris-linked-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merge/actions/list-hris-linked-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Candidates

| Action | Operation | Description |
| --- | --- | --- |
| [Get ATS Candidate](actions/get-ats-candidate.md) | read |  |
| [List ATS Candidates](actions/list-ats-candidates.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get CRM Account](actions/get-crm-account.md) | read |  |
| [Get HRIS Company](actions/get-hris-company.md) | read |  |
| [List CRM Accounts](actions/list-crm-accounts.md) | read |  |
| [List HRIS Companies](actions/list-hris-companies.md) | read |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounting Linked Account](actions/get-accounting-linked-account.md) | read |  |
| [Get ATS Linked Account](actions/get-ats-linked-account.md) | read |  |
| [Get CRM Linked Account](actions/get-crm-linked-account.md) | read |  |
| [Get HRIS Linked Account](actions/get-hris-linked-account.md) | read |  |
| [Get Ticketing Linked Account](actions/get-ticketing-linked-account.md) | read |  |
| [List Accounting Linked Accounts](actions/list-accounting-linked-accounts.md) | read |  |
| [List ATS Linked Accounts](actions/list-ats-linked-accounts.md) | read |  |
| [List CRM Linked Accounts](actions/list-crm-linked-accounts.md) | read |  |
| [List HRIS Linked Accounts](actions/list-hris-linked-accounts.md) | read |  |
| [List Ticketing Linked Accounts](actions/list-ticketing-linked-accounts.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get CRM Contact](actions/get-crm-contact.md) | read |  |
| [List CRM Contacts](actions/list-crm-contacts.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get HRIS Employee](actions/get-hris-employee.md) | read |  |
| [List HRIS Employees](actions/list-hris-employees.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounting Invoice](actions/get-accounting-invoice.md) | read |  |
| [List Accounting Invoices](actions/list-accounting-invoices.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get ATS Job](actions/get-ats-job.md) | read |  |
| [List ATS Jobs](actions/list-ats-jobs.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounting Payment](actions/get-accounting-payment.md) | read |  |
| [List Accounting Payments](actions/list-accounting-payments.md) | read |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticketing Ticket](actions/get-ticketing-ticket.md) | read |  |
| [List Ticketing Tickets](actions/list-ticketing-tickets.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticketing User](actions/get-ticketing-user.md) | read |  |
| [List Ticketing Users](actions/list-ticketing-users.md) | read |  |

