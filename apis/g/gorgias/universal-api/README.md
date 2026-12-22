# <img src="https://images.mindcloud.co/apps/icons/gorgias_1775166128245.png" alt="Gorgias logo" width="28" height="28"> Gorgias: Universal API

Connect Gorgias to read and manage support data including account, customers, tickets, users, tags, macros, rules, views, widgets, and related helpdesk resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gorgias/latest
- **Category:** Support / Ticketing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gorgias.com
- **Vendor API docs:** https://developers.gorgias.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account](actions/retrieve-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Account](actions/retrieve-account.md) | read | Retrieves account details from Gorgias. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Finds custom fields in Gorgias. |
| [Retrieve Custom Field](actions/retrieve-custom-field.md) | read | Retrieves a custom field from Gorgias. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Finds customers in Gorgias. |
| [Retrieve Customer](actions/retrieve-customer.md) | read | Retrieves a customer from Gorgias. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Finds events in Gorgias. |
| [Retrieve Event](actions/retrieve-event.md) | read | Retrieves an event from Gorgias. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations](actions/list-integrations.md) | read | Finds integrations in Gorgias. |
| [Retrieve Integration](actions/retrieve-integration.md) | read | Retrieves an integration from Gorgias. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read | Finds jobs in Gorgias. |
| [Retrieve Job](actions/retrieve-job.md) | read | Retrieves a job from Gorgias. |

### Macro

| Action | Operation | Description |
| --- | --- | --- |
| [List Macros](actions/list-macros.md) | read | Finds macros in Gorgias. |
| [Retrieve Macro](actions/retrieve-macro.md) | read | Retrieves a macro from Gorgias. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Finds messages in Gorgias. |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Rules](actions/list-rules.md) | read | Finds rules in Gorgias. |
| [Retrieve Rule](actions/retrieve-rule.md) | read | Retrieves a rule from Gorgias. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Resources](actions/search-resources.md) | read | Finds resources in Gorgias by query. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [List Settings](actions/list-settings.md) | read | Finds account settings in Gorgias. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Finds satisfaction surveys in Gorgias. |
| [Retrieve Survey](actions/retrieve-survey.md) | read | Retrieves a satisfaction survey from Gorgias. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Finds tags in Gorgias. |
| [Retrieve Tag](actions/retrieve-tag.md) | read | Retrieves a tag from Gorgias. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Finds teams in Gorgias. |
| [Retrieve Team](actions/retrieve-team.md) | read | Retrieves a team from Gorgias. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Tickets](actions/list-tickets.md) | read | Finds tickets in Gorgias. |
| [Retrieve Ticket](actions/retrieve-ticket.md) | read | Retrieves a ticket from Gorgias. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Finds users in Gorgias. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from Gorgias. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read | Finds views in Gorgias. |
| [Retrieve View](actions/retrieve-view.md) | read | Retrieves a view from Gorgias. |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [List Widgets](actions/list-widgets.md) | read | Finds widgets in Gorgias. |
| [Retrieve Widget](actions/retrieve-widget.md) | read | Retrieves a widget from Gorgias. |

