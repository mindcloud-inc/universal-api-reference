# <img src="https://images.mindcloud.co/apps/icons/images-25_1776795002896.png" alt="Dolibarr logo" width="28" height="28"> Dolibarr: Universal API

Dolibarr is an open-source ERP and CRM suite for managing business operations such as users, company setup, agenda events, categories, documents, and other enabled Dolibarr modules through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dolibarr/latest
- **Category:** Commerce / ERP
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dolibarr.org/
- **Vendor API docs:** https://wiki.dolibarr.org/index.php/Module_Web_Services_API_REST_(developer)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Status](actions/get-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Enabled Modules](actions/list-enabled-modules.md) | read | Retrieves a list of enabled modules from Dolibarr. |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agenda Event](actions/get-agenda-event.md) | read | Retrieves an agenda event from Dolibarr. |
| [List Agenda Events](actions/list-agenda-events.md) | read | Retrieves a list of agenda events from Dolibarr. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Dolibarr. |
| [List Categories](actions/list-categories.md) | read | Retrieves a list of categories from Dolibarr. |
| [List Object Categories](actions/list-object-categories.md) | read | Retrieves categories for an object in Dolibarr. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Setup](actions/get-company-setup.md) | read | Retrieves company properties from Dolibarr. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Retrieves documents for a specific Dolibarr record. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Template](actions/get-email-template.md) | read | Retrieves an email template from Dolibarr. |
| [Get Email Template By Label](actions/get-email-template-by-label.md) | read | Retrieves an email template from Dolibarr by label. |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves a list of email templates from Dolibarr. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Group](actions/get-user-group.md) | read | Retrieves a user group from Dolibarr. |
| [List Current User Groups](actions/list-current-user-groups.md) | read | Retrieves the current user's groups from Dolibarr. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country](actions/get-country.md) | read | Retrieves a country from Dolibarr. |
| [Get Country By Code](actions/get-country-by-code.md) | read | Retrieves a country from Dolibarr by code. |
| [Get Country By ISO](actions/get-country-by-iso.md) | read | Retrieves a country from Dolibarr by ISO code. |
| [Get State](actions/get-state.md) | read | Retrieves a state or province from Dolibarr. |
| [List Countries](actions/list-countries.md) | read | Retrieves a list of countries from Dolibarr. |
| [List States](actions/list-states.md) | read | Retrieves a list of states from Dolibarr. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status](actions/get-status.md) | read | Retrieves status information for the Dolibarr instance. |

### Triggers

| Action | Operation | Description |
| --- | --- | --- |
| [List Action Triggers](actions/list-action-triggers.md) | read | Retrieves a list of action triggers from Dolibarr. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Object Link](actions/get-object-link.md) | read | Retrieves an object link from Dolibarr. |
| [List Category Objects](actions/list-category-objects.md) | read | Retrieves objects from a Dolibarr category. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves a list of currencies from Dolibarr. |
| [List Object Links](actions/list-object-links.md) | read | Retrieves object links from Dolibarr by linked object values. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Info](actions/get-current-user-info.md) | read | Retrieves the current user's details from Dolibarr. |
| [Get User](actions/get-user.md) | read | Retrieves a user record from Dolibarr. |
| [Get User By Email](actions/get-user-by-email.md) | read | Retrieves a user from Dolibarr by email address. |
| [Get User By Login](actions/get-user-by-login.md) | read | Retrieves a user from Dolibarr by login. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Dolibarr. |

