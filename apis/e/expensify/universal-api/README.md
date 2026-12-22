# <img src="https://images.mindcloud.co/apps/icons/images-7_1774367621628.png" alt="Expensify logo" width="28" height="28"> Expensify: Universal API

Expensify is an expense management platform. This app wraps the Expensify Integration Server for policy, report, export, and related back-office automation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/expensify/latest
- **Category:** Commerce / Accounting
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.expensify.com/
- **Vendor API docs:** https://integrations.expensify.com/Integration-Server/doc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Policies](actions/list-policies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expensify/actions/list-policies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Domain Card

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain Cards](actions/list-domain-cards.md) | read | Retrieves domain cards from Expensify. |

### Downloaded File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Generated File](actions/download-generated-file.md) | read | Retrieves a generated file from Expensify. |

### Employee Sync Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Dry Run Domain Group Assignment](actions/dry-run-domain-group-assignment.md) | read | Retrieves a dry-run domain group assignment result from Expensify. |
| [Dry Run Employee Sync](actions/dry-run-employee-sync.md) | read | Retrieves a dry-run employee sync result from Expensify. |
| [Dry Run Employee Sync From SFTP](actions/dry-run-employee-sync-from-sftp.md) | read | Retrieves a dry-run employee sync from SFTP in Expensify. |
| [Dry Run Employee Sync From URL](actions/dry-run-employee-sync-from-url.md) | read | Retrieves a dry-run employee sync from a URL in Expensify. |
| [Dry Run Employee Terminations](actions/dry-run-employee-terminations.md) | read | Retrieves a dry-run employee termination result from Expensify. |

### Employee Sync Result

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Employees To Domain Groups](actions/assign-employees-to-domain-groups.md) | update | Updates employee domain group assignments in Expensify. |
| [Sync Additional Policy Memberships](actions/sync-additional-policy-memberships.md) | update | Updates additional policy memberships in Expensify. |
| [Sync Employee Default Tags](actions/sync-employee-default-tags.md) | update | Updates employee default tags in Expensify. |
| [Sync Employee Primary Policies](actions/sync-employee-primary-policies.md) | update | Updates employee primary policies in Expensify. |
| [Sync Employee Roles](actions/sync-employee-roles.md) | update | Updates employee roles in Expensify. |
| [Sync Employees](actions/sync-employees.md) | update | Updates employees in Expensify. |
| [Sync Employees From SFTP](actions/sync-employees-from-sftp.md) | update | Updates employees in Expensify from SFTP. |
| [Sync Employees From URL](actions/sync-employees-from-url.md) | update | Updates employees in Expensify from a URL. |
| [Terminate Employees](actions/terminate-employees.md) | update | Updates employee terminations in Expensify. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expenses](actions/create-expenses.md) | create | Creates new expenses in Expensify. |

### Expense Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense Rule](actions/create-expense-rule.md) | create | Creates a new expense rule in Expensify. |
| [Update Expense Rule](actions/update-expense-rule.md) | update | Updates an existing expense rule in Expensify. |

### Generated File

| Action | Operation | Description |
| --- | --- | --- |
| [Export Reports](actions/export-reports.md) | read | Retrieves exported reports from Expensify. |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Create Policy](actions/create-policy.md) | create | Creates a new policy in Expensify. |
| [List Policies](actions/list-policies.md) | read | Retrieves policies from Expensify. |

### Policy Category

| Action | Operation | Description |
| --- | --- | --- |
| [Update Policy Categories](actions/update-policy-categories.md) | update | Updates policy categories in Expensify. |

### Policy Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Policies](actions/get-policies.md) | read | Retrieves specific policies from Expensify. |

### Policy Report Field

| Action | Operation | Description |
| --- | --- | --- |
| [Update Policy Report Fields](actions/update-policy-report-fields.md) | update | Updates policy report fields in Expensify. |

### Policy Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Update Policy Tags](actions/update-policy-tags.md) | update | Updates policy tags in Expensify. |

### Reconciliation File

| Action | Operation | Description |
| --- | --- | --- |
| [Run Reconciliation Export](actions/run-reconciliation-export.md) | read | Retrieves a reconciliation export from Expensify. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Create Report](actions/create-report.md) | create | Creates a new report in Expensify. |

### Report Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Report Status](actions/update-report-status.md) | update | Updates a report status in Expensify. |

### Tag Approver

| Action | Operation | Description |
| --- | --- | --- |
| [Update Tag Approvers](actions/update-tag-approvers.md) | update | Updates tag approvers in Expensify. |

