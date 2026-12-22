# <img src="https://images.mindcloud.co/apps/icons/freshsales-classic-512x520_1773870996882.png" alt="Freshsales Classic logo" width="28" height="28"> Freshsales Classic: Universal API

Freshsales Classic is a Freshworks CRM integration for managing contacts, accounts, deals, tasks, search, and related sales data through the legacy Freshsales API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freshsalesClassic/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://support.freshsales.io/
- **Vendor API docs:** https://developers.freshworks.com/crm/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Owners](actions/list-owners.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-owners/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List All Account Fields](actions/list-all-account-fields.md) | read | Retrieves account fields from Freshsales Classic. |
| [List All Accounts](actions/list-all-accounts.md) | read | Retrieves accounts from a Freshsales Classic view. |
| [View an Account](actions/view-an-account.md) | read | Retrieves an account from Freshsales Classic. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Activities](actions/list-contact-activities.md) | read | Retrieves activities for a contact from Freshsales Classic. |

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [List All Appointments](actions/list-all-appointments.md) | read | Retrieves appointments from Freshsales Classic. |
| [View an Appointment](actions/view-an-appointment.md) | read | Retrieves an appointment from Freshsales Classic. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Freshsales Classic. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List All Contact Fields](actions/list-all-contact-fields.md) | read | Retrieves contact fields from Freshsales Classic. |
| [List All Contacts](actions/list-all-contacts.md) | read | Retrieves contacts from a Freshsales Classic view. |
| [List Contact Statuses](actions/list-contact-statuses.md) | read | Retrieves contact statuses from Freshsales Classic. |
| [View a Contact](actions/view-a-contact.md) | read | Retrieves a contact from Freshsales Classic. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [List All Deal Fields](actions/list-all-deal-fields.md) | read | Retrieves deal fields from Freshsales Classic. |
| [List All Deals](actions/list-all-deals.md) | read | Retrieves deals from a Freshsales Classic view. |
| [View a Deal](actions/view-a-deal.md) | read | Retrieves a deal from Freshsales Classic. |

### Deal Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Deal Stages](actions/list-deal-stages.md) | read | Retrieves deal stages from Freshsales Classic. |

### Engagements

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Activity Types](actions/list-sales-activity-types.md) | read | Retrieves sales activity types from Freshsales Classic. |

### Lifecycle

| Action | Operation | Description |
| --- | --- | --- |
| [List Lifecycle Stages](actions/list-lifecycle-stages.md) | read | Retrieves lifecycle stages from Freshsales Classic. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Deal Pipelines](actions/list-deal-pipelines.md) | read | Retrieves deal pipelines from Freshsales Classic. |

### Sales Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List All Sales Activities](actions/list-all-sales-activities.md) | read | Retrieves sales activities from Freshsales Classic. |
| [List All Sales Activity Fields](actions/list-all-sales-activity-fields.md) | read | Retrieves sales activity fields from Freshsales Classic. |
| [View a Sales Activity](actions/view-a-sales-activity.md) | read | Retrieves a sales activity from Freshsales Classic. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Search](actions/lookup-search.md) | read | Finds lookup records in Freshsales Classic by query. |
| [Search](actions/search.md) | read | Finds records in Freshsales Classic by query. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List All Tasks](actions/list-all-tasks.md) | read | Retrieves tasks from Freshsales Classic. |
| [View a Task](actions/view-a-task.md) | read | Retrieves a task from Freshsales Classic. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Owners](actions/list-owners.md) | read | Retrieves owners from Freshsales Classic. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Views](actions/list-account-views.md) | read | Retrieves account views from Freshsales Classic. |
| [List Contact Views](actions/list-contact-views.md) | read | Retrieves contact views from Freshsales Classic. |
| [List Deal Views](actions/list-deal-views.md) | read | Retrieves deal views from Freshsales Classic. |

