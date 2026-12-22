# <img src="https://images.mindcloud.co/apps/icons/calendarhero-icon_1775660122479.png" alt="CalendarHero logo" width="28" height="28"> CalendarHero: Universal API

Schedule meetings, manage contacts, coordinate meeting requests, and administer CalendarHero account settings and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/calendarHero/latest
- **Category:** Productivity / Scheduling
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://calendarhero.com
- **Vendor API docs:** https://api.calendarhero.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendarHero/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Update Address](actions/update-address.md) | update | Updates an address in CalendarHero. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Update Restricted Apps](actions/update-restricted-apps.md) | update | Updates restricted apps in CalendarHero. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in CalendarHero. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from CalendarHero. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from CalendarHero. |
| [Get Contact Count](actions/get-contact-count.md) | read | Retrieves the contact count from CalendarHero. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in CalendarHero by search criteria. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in CalendarHero. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Directory](actions/create-directory.md) | create | Creates a directory in CalendarHero. |
| [Delete Directory](actions/delete-directory.md) | delete | Deletes a directory from CalendarHero. |
| [Get Directory](actions/get-directory.md) | read | Retrieves a directory from CalendarHero. |
| [List Directories](actions/list-directories.md) | read | Retrieves directories from CalendarHero. |
| [Update Directory](actions/update-directory.md) | update | Updates a directory in CalendarHero. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Providers](actions/get-providers.md) | read | Retrieves providers from CalendarHero. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Update Work Location](actions/update-work-location.md) | update | Updates a work location in CalendarHero. |

### Meetings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting Type](actions/create-meeting-type.md) | create | Creates a meeting type in CalendarHero. |
| [Delete Meeting Type](actions/delete-meeting-type.md) | delete | Deletes a meeting type from CalendarHero. |
| [Get Meeting Categories](actions/get-meeting-categories.md) | read | Retrieves meeting category stats from CalendarHero. |
| [Import Calendly Event Types](actions/import-calendly-event-types.md) | read | Imports Calendly event types into CalendarHero. |
| [List Meeting Types](actions/list-meeting-types.md) | read | Retrieves meeting types from CalendarHero. |
| [List Meetings](actions/list-meetings.md) | read | Retrieves meetings from CalendarHero within a timeframe. |
| [Share Meeting Type](actions/share-meeting-type.md) | create | Shares a meeting type in CalendarHero. |
| [Update Meeting Type](actions/update-meeting-type.md) | update | Updates a meeting type in CalendarHero. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Web Message](actions/create-web-message.md) | create | Sends a web message to the CalendarHero assistant. |
| [Get Web Message](actions/get-web-message.md) | read | Retrieves a web message reply from CalendarHero. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from CalendarHero. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Result](actions/get-search-result.md) | read | Retrieves a search result from CalendarHero. |
| [Search Integrations](actions/search-integrations.md) | read | Finds integrations in CalendarHero by query term. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Savings](actions/get-savings.md) | read | Retrieves savings information from CalendarHero. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting Task](actions/create-meeting-task.md) | create | Creates a meeting task in CalendarHero. |
| [Delete Meeting Task](actions/delete-meeting-task.md) | delete | Deletes a meeting task from CalendarHero. |
| [List Meeting Tasks](actions/list-meeting-tasks.md) | read | Retrieves meeting tasks from CalendarHero. |
| [Remind Meeting Task](actions/remind-meeting-task.md) | update | Sends a meeting task reminder in CalendarHero. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Update User Info](actions/update-user-info.md) | update | Updates user info in CalendarHero. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from CalendarHero. |
| [Update User](actions/update-user.md) | update | Updates a user in CalendarHero. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in CalendarHero. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from CalendarHero. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from CalendarHero. |

### Webhook Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Sample](actions/get-webhook-sample.md) | read | Retrieves a webhook sample from CalendarHero. |

