# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-23-as-11_1776954178951.png" alt="GoDial logo" width="28" height="28"> GoDial: Universal API

SIM-based autodialer and CRM for managing teams, accounts, lists, contacts, tasks, and call logs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goDial/latest
- **Category:** Support / Contact Center
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://godial.cc
- **Vendor API docs:** https://godial.stoplight.io/docs/godial/cd4edf0828dd6-go-dial-crm-external-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/team-list.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDial/actions/team-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Logs](actions/log-list.md) | read | Retrieves a list of call logs from GoDial. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/contact-add.md) | create | Creates a new contact in GoDial. |
| [Move Contact to List](actions/contact-change-list.md) | update | Moves a contact to another list in GoDial. |
| [Delete Contact by Phone Number](actions/contact-delete-by-phone-number.md) | delete | Deletes a contact from GoDial by phone number and list ID. |
| [Log Contact Disposition](actions/contact-dispose.md) | update | Logs a disposition for a contact in GoDial. |
| [List Contacts](actions/contact-list.md) | read | Retrieves contacts from a specific GoDial contact list. |
| [Delete Contact](actions/contact-remove.md) | delete | Deletes an existing contact from GoDial. |
| [Update Contact](actions/contact-update.md) | update | Updates an existing contact in GoDial. |
| [Get Contact](actions/contact-view.md) | read | Retrieves details for a contact from GoDial. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/lists-add.md) | create | Creates a new contact list in GoDial. |
| [Assign Contact List to User](actions/lists-assign.md) | update | Assigns a contact list to a user in GoDial. |
| [Unassign Contact List from User](actions/lists-detach.md) | update | Unassigns a contact list from a user in GoDial. |
| [List Contact Lists](actions/lists-list.md) | read | Retrieves a list of contact lists from GoDial. |
| [Delete Contact List](actions/lists-remove.md) | delete | Deletes an existing contact list from GoDial. |
| [Update Contact List](actions/lists-update.md) | update | Updates an existing contact list in GoDial. |
| [Get Contact List](actions/lists-view.md) | read | Retrieves a contact list from GoDial. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/task-add.md) | create | Creates a new task in GoDial. |
| [List Tasks](actions/task-list.md) | read | Retrieves a list of tasks from GoDial. |
| [Delete Task](actions/task-remove.md) | delete | Deletes an existing task from GoDial. |
| [Update Task](actions/task-update.md) | update | Updates an existing task in GoDial. |
| [Get Task](actions/task-view.md) | read | Retrieves details for a task from GoDial. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/team-add.md) | create | Creates a new team in GoDial. |
| [List Teams](actions/team-list.md) | read | Retrieves a list of teams from GoDial. |
| [Delete Team](actions/team-remove.md) | delete | Deletes an existing team from GoDial. |
| [Update Team](actions/team-update.md) | update | Updates an existing team in GoDial. |
| [Get Team](actions/team-view.md) | read | Retrieves details for a team from GoDial. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/accounts-add.md) | create | Creates a new user in GoDial. |
| [List Users](actions/accounts-list.md) | read | Retrieves a list of users from GoDial. |
| [Delete User](actions/accounts-remove.md) | delete | Deletes an existing user from GoDial. |
| [Update User](actions/accounts-update.md) | update | Updates an existing user in GoDial. |
| [Get User](actions/accounts-view.md) | read | Retrieves details for a user from GoDial. |

