# <img src="https://images.mindcloud.co/apps/icons/images-6_1774381394730.jpeg" alt="HelpCrunch logo" width="28" height="28"> HelpCrunch: Universal API

Manage customers, chats, messages, departments, and support activity in HelpCrunch.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/helpCrunch/latest
- **Category:** Support / Ticketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://helpcrunch.com
- **Vendor API docs:** https://docs.helpcrunch.com/en/rest-api-v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpCrunch/actions/list-customers/run" \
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

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [List Applications](actions/list-applications.md) | read | Retrieves a list of applications from HelpCrunch. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/create-chat.md) | create | Creates a new chat in HelpCrunch. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a single chat from HelpCrunch. |
| [List Chats](actions/list-chats.md) | read | Retrieves a list of chats from HelpCrunch. |
| [Mark Chat As Read By Agent](actions/mark-chat-as-read-by-agent.md) | update | Marks a chat as read by an agent in HelpCrunch. |
| [Mark Chat As Read By Customer](actions/mark-chat-as-read-by-customer.md) | update | Marks a chat as read by a customer in HelpCrunch. |
| [Rate Chat](actions/rate-chat.md) | update | Updates a chat's rating in HelpCrunch. |
| [Search Chats](actions/search-chats.md) | read | Finds chats in HelpCrunch using search filters. |
| [Snooze Chat](actions/snooze-chat.md) | update | Updates a chat's snooze status in HelpCrunch. |
| [Update Chat Assignee](actions/update-chat-assignee.md) | update | Updates a chat's assignee in HelpCrunch. |
| [Update Chat Department](actions/update-chat-department.md) | update | Updates a chat's department in HelpCrunch. |
| [Update Chat Status](actions/update-chat-status.md) | update | Updates a chat's status in HelpCrunch. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Update Customers](actions/batch-update-customers.md) | update | Updates multiple customer records in HelpCrunch. |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in HelpCrunch. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from HelpCrunch. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a single customer from HelpCrunch. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from HelpCrunch. |
| [Patch Customer](actions/patch-customer.md) | update | Updates an existing customer in HelpCrunch. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in HelpCrunch using search filters. |
| [Tag Customer](actions/tag-customer.md) | update | Adds tags to a customer in HelpCrunch. |
| [Untag Customer](actions/untag-customer.md) | update | Removes tags from a customer in HelpCrunch. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in HelpCrunch. |

### Customer Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer Event](actions/add-customer-event.md) | create | Creates a new customer event in HelpCrunch. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read | Retrieves a list of departments from HelpCrunch. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent Message](actions/create-agent-message.md) | create | Creates an agent message in HelpCrunch. |
| [Create Customer Message](actions/create-customer-message.md) | create | Creates a customer message in HelpCrunch. |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves messages from a chat in HelpCrunch. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Availability Status](actions/get-team-availability-status.md) | read | Retrieves team availability status from HelpCrunch. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves a list of team members from HelpCrunch. |
| [Unsubscribe Team Member](actions/unsubscribe-team-member.md) | update | Unsubscribes a team member in HelpCrunch. |

