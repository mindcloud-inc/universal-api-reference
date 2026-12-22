# <img src="https://images.mindcloud.co/apps/icons/sales-cookie_1777045658566.png" alt="Sales Cookie logo" width="28" height="28"> Sales Cookie: Universal API

Import transactions and read commission calculations and incentive data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesCookie/latest
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://salescookie.com/
- **Vendor API docs:** https://support2.salescookie.com/portal/en/kb/articles/kb-how-can-i-access-sales-incentive-data-using-api-calls

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calculations](actions/list-calculations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesCookie/actions/list-calculations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List Alerts](actions/list-alerts.md) | read | Retrieves workspace alerts from Sales Cookie. |

### Announcement

| Action | Operation | Description |
| --- | --- | --- |
| [List Announcements](actions/list-announcements.md) | read | Retrieves workspace announcements from Sales Cookie. |

### Calculation

| Action | Operation | Description |
| --- | --- | --- |
| [List Calculations](actions/list-calculations.md) | read | Retrieves calculation records from Sales Cookie. |

### Calculationcommission

| Action | Operation | Description |
| --- | --- | --- |
| [List Calculation Commissions](actions/list-calculation-commissions.md) | read | Retrieves calculation commissions from Sales Cookie. |

### Calculationcredit

| Action | Operation | Description |
| --- | --- | --- |
| [List Calculation Credits](actions/list-calculation-credits.md) | read | Retrieves calculation credits from Sales Cookie. |

### Calculationresult

| Action | Operation | Description |
| --- | --- | --- |
| [List Calculation Results](actions/list-calculation-results.md) | read | Retrieves calculation results from Sales Cookie. |

### Catalogentry

| Action | Operation | Description |
| --- | --- | --- |
| [List Catalog Entries](actions/list-catalog-entries.md) | read | Retrieves product catalog entries from Sales Cookie. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Properties](actions/get-custom-properties.md) | read | Retrieves custom properties for a Sales Cookie entity. |
| [List Custom Variables](actions/list-custom-variables.md) | read | Retrieves custom variables from Sales Cookie. |
| [Set Custom Properties](actions/set-custom-properties.md) | update | Replaces custom properties on a Sales Cookie entity. |

### Eventlog

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Logs](actions/list-event-logs.md) | read | Retrieves workspace event logs from Sales Cookie. |

### Import Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Import Transactions](actions/import-transactions.md) | create | Imports transaction CSV data into Sales Cookie. |
| [Prepare Full Transaction Import](actions/prepare-full-transaction-import.md) | create | Prepares a transaction import batch in Sales Cookie. |
| [Upload Transactions Csv](actions/upload-transactions-csv.md) | create | Uploads transaction CSV data to Sales Cookie. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Team](actions/add-user-to-team.md) | create | Adds a user to a team in Sales Cookie. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team member records from Sales Cookie. |
| [Remove User From Team](actions/remove-user-from-team.md) | delete | Removes a user from a team in Sales Cookie. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves commission plans from Sales Cookie. |

### Planenrollment

| Action | Operation | Description |
| --- | --- | --- |
| [List Plan Enrollments](actions/list-plan-enrollments.md) | read | Retrieves plan enrollments from Sales Cookie. |

### Planrole

| Action | Operation | Description |
| --- | --- | --- |
| [List Plan Roles](actions/list-plan-roles.md) | read | Retrieves plan roles from Sales Cookie. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves published reports from Sales Cookie. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Retrieves incentive surveys from Sales Cookie. |

### Surveyresult

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Results](actions/list-survey-results.md) | read | Retrieves survey results from Sales Cookie. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Team](actions/create-or-update-team.md) | update | Creates or updates a team in Sales Cookie by name. |
| [List Team Aliases](actions/list-team-aliases.md) | read | Retrieves team aliases from Sales Cookie. |
| [List Teams](actions/list-teams.md) | read | Retrieves workspace teams from Sales Cookie. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | Creates or updates a transaction in Sales Cookie by unique ID. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves commission transactions from Sales Cookie. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update User](actions/create-or-update-user.md) | update | Creates or updates a user in Sales Cookie by email address. |
| [List User Aliases](actions/list-user-aliases.md) | read | Retrieves user aliases from Sales Cookie. |
| [List Users](actions/list-users.md) | read | Retrieves workspace users from Sales Cookie. |

### Workspacerole

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Roles](actions/list-workspace-roles.md) | read | Retrieves workspace roles from Sales Cookie. |

### Workspacesetting

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Settings](actions/list-workspace-settings.md) | read | Retrieves workspace settings from Sales Cookie. |

