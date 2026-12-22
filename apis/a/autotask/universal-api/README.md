# <img src="https://images.mindcloud.co/apps/icons/autotask_1784569363832.png" alt="Autotask logo" width="28" height="28"> Autotask: Universal API

Autotask: Manage companies, opportunities, projects, contacts, resources, and attachments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/autotask/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kaseya.com/products/
- **Vendor API docs:** https://www.autotask.net/help/developerhelp/Content/APIs/REST/REST_API_Home.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Connection](actions/test-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autotask/actions/test-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Count Contacts](actions/count-contacts.md) | read |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Get Contact Entity Information](actions/get-contact-entity-information.md) | read |  |
| [Get Contact Fields](actions/get-contact-fields.md) | read |  |
| [Get Contact User-Defined Fields](actions/get-contact-user-defined-fields.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Count Opportunities](actions/count-opportunities.md) | read |  |
| [Create Opportunity](actions/create-opportunity.md) | create |  |
| [Get Opportunity](actions/get-opportunity.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |
| [Update Opportunity](actions/update-opportunity.md) | update |  |

### Opportunity Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity Attachment](actions/create-opportunity-attachment.md) | create |  |
| [Get Opportunity Attachment](actions/get-opportunity-attachment.md) | read |  |
| [List Opportunity Attachments](actions/list-opportunity-attachments.md) | read |  |

### Opportunity Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity Category](actions/get-opportunity-category.md) | read |  |
| [List Opportunity Categories](actions/list-opportunity-categories.md) | read |  |

### Opportunity Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity Fields](actions/get-opportunity-fields.md) | read |  |

### Opportunity User-defined Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity User-Defined Fields](actions/get-opportunity-user-defined-fields.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Count Projects](actions/count-projects.md) | read |  |
| [Get Project](actions/get-project.md) | read |  |
| [Get Project Entity Information](actions/get-project-entity-information.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Project Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Attachment](actions/get-project-attachment.md) | read |  |
| [List Project Attachments](actions/list-project-attachments.md) | read |  |

### Project Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Fields](actions/get-project-fields.md) | read |  |

### Project User-defined Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project User-Defined Fields](actions/get-project-user-defined-fields.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [List Resources](actions/list-resources.md) | read |  |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Test Connection](actions/test-connection.md) | read |  |

