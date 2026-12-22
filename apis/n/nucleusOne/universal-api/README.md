# <img src="https://images.mindcloud.co/apps/icons/nucleus-one-dark2-1_1775563754590.png" alt="Nucleus One logo" width="28" height="28"> Nucleus One: Universal API

Access Nucleus One organizations, projects, documents, folders, tasks, comments, forms, approvals, and related workflow resources via the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nucleusOne/latest
- **Category:** Content & Files / Storage
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nucleus.one
- **Vendor API docs:** https://client-api.nucleus.one/api/v1/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Stats](actions/get-task-stats.md) | read | Retrieves task statistics from a Nucleus One project. |

### Approvals

| Action | Operation | Description |
| --- | --- | --- |
| [List Approvals](actions/list-approvals.md) | read | Retrieves pending approvals from a Nucleus One project. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Comments](actions/list-project-comments.md) | read | Retrieves project comments from Nucleus One. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations available to the current Nucleus One user. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Retrieves project documents from Nucleus One. |
| [List Recently Accessed Documents](actions/list-recently-accessed-documents.md) | read | Retrieves recently accessed documents from a Nucleus One organization. |
| [List Recycle Bin Documents](actions/list-recycle-bin-documents.md) | read | Retrieves recycle bin documents from a Nucleus One project. |
| [Search Project Documents](actions/search-project-documents.md) | read | Finds project documents in Nucleus One by search query. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Folders](actions/list-document-folders.md) | read | Retrieves document folders from a Nucleus One project. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Templates](actions/list-form-templates.md) | read | Retrieves form templates from a Nucleus One project. |
| [List Recent Document Signature Forms](actions/list-recent-document-signature-forms.md) | read | Retrieves recent document signature forms from Nucleus One. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves project groups from Nucleus One. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Membership Package](actions/get-organization-membership-package.md) | read | Retrieves organization membership details from Nucleus One. |
| [Get Organization Permissions](actions/get-organization-permissions.md) | read | Retrieves organization permissions from Nucleus One. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Nucleus One. |
| [List Project Membership Packages](actions/list-project-membership-packages.md) | read | Retrieves project memberships from a Nucleus One organization. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Nucleus One organization. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Subscriptions](actions/list-document-subscriptions.md) | read | Retrieves document subscriptions from a Nucleus One project. |
| [List Task Subscriptions](actions/list-task-subscriptions.md) | read | Retrieves task subscriptions from a Nucleus One project. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves project tags from Nucleus One. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Completed Tasks](actions/list-completed-tasks.md) | read | Retrieves completed tasks from a Nucleus One project. |
| [List Denied Tasks](actions/list-denied-tasks.md) | read | Retrieves denied tasks from a Nucleus One project. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from a Nucleus One project. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Settings](actions/get-project-settings.md) | read | Retrieves project settings from Nucleus One. |
| [List Document Filter Sort Fields](actions/list-document-filter-sort-fields.md) | read | Retrieves document filter and sort fields from Nucleus One. |
| [List Fields](actions/list-fields.md) | read | Retrieves project fields from Nucleus One. |
| [Search Organization Content](actions/search-organization-content.md) | read | Finds organization content in Nucleus One by search query. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves the current user profile from Nucleus One. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project members from Nucleus One. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Processes](actions/list-processes.md) | read | Retrieves project processes from Nucleus One. |

