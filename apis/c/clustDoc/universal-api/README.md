# <img src="https://images.mindcloud.co/apps/icons/images-24_1774884289236.png" alt="ClustDoc logo" width="28" height="28"> ClustDoc: Universal API

Manage Clustdoc teams, contacts, templates, applications, forms, portals, tags, and custom data fields through the Clustdoc REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clustDoc/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clustdoc.com
- **Vendor API docs:** https://clustdoc.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Application](actions/create-application.md) | create |  |
| [List Applications](actions/list-applications.md) | read |  |
| [List Applications By Status](actions/list-applications-by-status.md) | read |  |
| [List Applications By Template](actions/list-applications-by-template.md) | read |  |
| [List On-Time Applications](actions/list-on-time-applications.md) | read |  |
| [Search Applications](actions/search-applications.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Search Companies](actions/search-companies.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [List Active Contacts](actions/list-active-contacts.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Search Contacts](actions/search-contacts.md) | read |  |
| [Search Contacts By Email](actions/search-contacts-by-email.md) | read |  |

### Data Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Field](actions/create-data-field.md) | create |  |
| [List Data Fields](actions/list-data-fields.md) | read |  |
| [List Data Fields By Parent Type](actions/list-data-fields-by-parent-type.md) | read |  |
| [List Text Data Fields](actions/list-text-data-fields.md) | read |  |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create |  |
| [List Forms](actions/list-forms.md) | read |  |
| [Search Forms By Title](actions/search-forms-by-title.md) | read |  |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Portal](actions/create-portal.md) | create |  |
| [List Portals](actions/list-portals.md) | read |  |
| [Search Portals By Title](actions/search-portals-by-title.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Search Tags](actions/search-tags.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Current Teams](actions/list-current-teams.md) | read |  |
| [List Teams](actions/list-teams.md) | read |  |
| [Search Teams](actions/search-teams.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [List Live Templates](actions/list-live-templates.md) | read |  |
| [List Phone Collection Templates](actions/list-phone-collection-templates.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |
| [List Templates By Background](actions/list-templates-by-background.md) | read |  |
| [List Templates By Language](actions/list-templates-by-language.md) | read |  |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [List Uploads](actions/list-uploads.md) | read |  |
| [List Uploads By Dossier Item](actions/list-uploads-by-dossier-item.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Owner Users](actions/list-owner-users.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Search Users](actions/search-users.md) | read |  |

