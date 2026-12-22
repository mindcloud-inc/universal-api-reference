# <img src="https://images.mindcloud.co/apps/icons/anabix-crm-icon-unplated_1775860706604.png" alt="Anabix CRM logo" width="28" height="28"> Anabix CRM: Universal API

Manage Anabix CRM contacts, companies, deals, tasks, activities, lists, and users.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/anabixCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.anabix.cz
- **Vendor API docs:** https://www.anabix.cz/wp-content/uploads/2025/02/anabix_api_manual-2025.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anabixCRM/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in Anabix CRM. |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Anabix CRM. |
| [List Activities](actions/list-activities.md) | read | Retrieves activity records from Anabix CRM. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in Anabix CRM. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Anabix CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Anabix CRM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from Anabix CRM. |
| [Manage Contact Lists](actions/manage-contact-lists.md) | update | Updates contact list memberships in Anabix CRM. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Anabix CRM. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Anabix CRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from Anabix CRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves deal records from Anabix CRM. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Anabix CRM. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in Anabix CRM. |
| [Get List](actions/get-list.md) | read | Retrieves a list from Anabix CRM. |
| [List Lists](actions/list-lists.md) | read | Retrieves list records from Anabix CRM. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in Anabix CRM. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Anabix CRM. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organization records from Anabix CRM. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Anabix CRM. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Anabix CRM. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Anabix CRM. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves task records from Anabix CRM. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Anabix CRM. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Users](actions/list-active-users.md) | read | Retrieves active users from Anabix CRM. |

