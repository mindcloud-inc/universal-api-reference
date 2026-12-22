# <img src="https://images.mindcloud.co/apps/icons/documentum_1776778195107.png" alt="Documentum logo" width="28" height="28"> Documentum: Universal API

Manage enterprise content, repositories, documents, folders, workflows, permissions, lifecycle operations, and compliant content processes in OpenText Documentum Content Management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/documentum/latest
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.opentext.com/products/documentum-content-management
- **Vendor API docs:** https://opentext.github.io/d2sv-sdk/23.4.0/bundle/pdf/OpenText%20Documentum%20D2FS%20REST%20Services%20Development%20Guide.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Repositories](actions/list-repositories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/list-repositories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Export Object Audit](actions/export-object-audit.md) | read |  |
| [Get Audit Trail Event Source Facets](actions/get-audit-trail-event-source-facets.md) | read |  |
| [Get Audit Trail Relative Date Facets](actions/get-audit-trail-relative-date-facets.md) | read |  |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Creation Profile](actions/get-creation-profile.md) | read |  |
| [Get D2 Type](actions/get-d2-type.md) | read |  |
| [Get Search Configuration](actions/get-search-configuration.md) | read |  |
| [List Creation Profiles](actions/list-creation-profiles.md) | read |  |
| [List D2 Types](actions/list-d2-types.md) | read |  |
| [List Search Configurations](actions/list-search-configurations.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Lifecycle State](actions/apply-lifecycle-state.md) | update |  |
| [Apply Template To Object](actions/apply-template-to-object.md) | update |  |
| [Check In Object Version](actions/check-in-object-version.md) | update |  |
| [Create D2 Object](actions/create-d2-object.md) | create |  |
| [Get Native Annotations](actions/get-native-annotations.md) | read |  |
| [List C2 Print URLs](actions/list-c2-print-urls.md) | read |  |
| [List C2 View URLs](actions/list-c2-view-urls.md) | read |  |
| [List Preview URLs](actions/list-preview-urls.md) | read |  |
| [Run Query Form Search](actions/run-query-form-search.md) | read |  |
| [Run Quick Search](actions/run-quick-search.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Export Object Locations](actions/export-object-locations.md) | read |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Update Workflow Task Notes](actions/update-workflow-task-notes.md) | update |  |

### Repositories

| Action | Operation | Description |
| --- | --- | --- |
| [List Repositories](actions/list-repositories.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Report Tasks](actions/get-workflow-report-tasks.md) | read |  |
| [Get Workflow Task Status](actions/get-workflow-task-status.md) | read |  |
| [List Workflow Tasks](actions/list-workflow-tasks.md) | read |  |
| [Update Workflow Task Status](actions/update-workflow-task-status.md) | update |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Templates](actions/list-document-templates.md) | read |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Encrypted DM Ticket](actions/get-encrypted-dm-ticket.md) | read |  |

