# <img src="https://images.mindcloud.co/apps/icons/unnamed_1774036300454.png" alt="Deel logo" width="28" height="28"> Deel: Universal API

Deel helps companies hire, manage, and pay global teams. This app wraps Deel's public API for contractor operations and workforce workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deel/latest
- **Category:** Human Resources / HRIS
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.deel.com
- **Vendor API docs:** https://developer.deel.com/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contracts](actions/list-contracts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deel/actions/list-contracts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Adjustment Categories](actions/list-adjustment-categories.md) | read | Retrieves the adjustment categories from Deel. |

### Contract Amendments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Amendment](actions/create-contract-amendment.md) | create | Creates a contract amendment in Deel. |
| [List Contract Amendments](actions/list-contract-amendments.md) | read | Retrieves the amendments for a contract from Deel. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Document](actions/create-contract-document.md) | create | Attaches a document to a contract in Deel. |
| [Create Contract Invitation](actions/create-contract-invitation.md) | create | Sends a contract invitation to a worker in Deel. |
| [Create Contract Signature](actions/create-contract-signature.md) | create | Signs a contract for the client in Deel. |
| [Create IC Contract](actions/create-ic-contract.md) | create | Creates a new IC contract in Deel. |
| [Get Contract](actions/get-contract.md) | read | Retrieves the details of a contract from Deel. |
| [Get Contract Invitations](actions/get-contract-invitations.md) | read |  |
| [Get Contract Invite](actions/get-contract-invite.md) | read | Retrieves the contract invite link from Deel. |
| [List Contract Payment Cycles](actions/list-contract-payment-cycles.md) | read | Retrieves contract payment cycles from Deel. |
| [List Contracts](actions/list-contracts.md) | read | Retrieves a paginated list of contracts from Deel. |
| [Update IC Contract](actions/update-ic-contract.md) | update | Updates an existing IC contract in Deel. |

### Milestones

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Milestone](actions/create-contract-milestone.md) | create | Creates a contract milestone in Deel. |
| [Delete Contract Milestone](actions/delete-contract-milestone.md) | delete | Deletes an existing contract milestone from Deel. |
| [Get Contract Milestone by ID](actions/get-contract-milestone-by-id.md) | read | Retrieves a contract milestone from Deel by ID. |
| [List Contract Milestones](actions/list-contract-milestones.md) | read | Retrieves milestones for a contract from Deel. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Task](actions/create-contract-task.md) | create | Creates a contract task in Deel. |
| [Create Contract Task Review](actions/create-contract-task-review.md) | create | Creates a contract task review in Deel. |
| [Delete Contract Task](actions/delete-contract-task.md) | delete | Deletes an existing contract task from Deel. |
| [List Contract Tasks](actions/list-contract-tasks.md) | read | Retrieves tasks for a contract from Deel. |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timesheet](actions/create-timesheet.md) | create | Creates a new timesheet in Deel. |
| [Create Timesheet Review](actions/create-timesheet-review.md) | create | Creates a timesheet review in Deel. |
| [Get Timesheet by ID](actions/get-timesheet-by-id.md) | read | Retrieves a timesheet from Deel by ID. |
| [List Contract Timesheets](actions/list-contract-timesheets.md) | read | Retrieves timesheets for a contract from Deel. |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves a paginated list of timesheets from Deel. |
| [Update Timesheet](actions/update-timesheet.md) | update | Updates an existing timesheet in Deel. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Adjustment](actions/create-contract-adjustment.md) | create | Creates a contract adjustment in Deel. |
| [Create Invoice Adjustment Review](actions/create-invoice-adjustment-review.md) | create | Creates an invoice adjustment review in Deel. |
| [Delete Contract Adjustment](actions/delete-contract-adjustment.md) | delete | Deletes an existing contract adjustment from Deel. |
| [Delete Invoice Adjustment](actions/delete-invoice-adjustment.md) | delete | Deletes an existing invoice adjustment from Deel. |
| [Get Contract Adjustment](actions/get-contract-adjustment.md) | read | Retrieves a contract adjustment from Deel. |
| [Get Invoice Adjustment by ID](actions/get-invoice-adjustment-by-id.md) | read | Retrieves an invoice adjustment from Deel by ID. |
| [List Contract Adjustments](actions/list-contract-adjustments.md) | read | Retrieves adjustments for a contract from Deel. |
| [List Contract Invoice Adjustments](actions/list-contract-invoice-adjustments.md) | read | Retrieves invoice adjustments for a contract from Deel. |
| [List Invoice Adjustments](actions/list-invoice-adjustments.md) | read | Retrieves the invoice adjustments from Deel. |
| [Update Contract Adjustment](actions/update-contract-adjustment.md) | update | Updates an existing contract adjustment in Deel. |

