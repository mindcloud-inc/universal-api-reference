# <img src="https://images.mindcloud.co/apps/icons/company-cam-icon_1782393138406.png" alt="CompanyCam logo" width="28" height="28"> CompanyCam: Universal API

Job site photo tools to manage work from anywhere.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/companyCam/latest
- **Category:** Support / Field Service
- **Actions:** 52
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://companycam.com/
- **Vendor API docs:** https://docs.companycam.com/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyCam/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (52)

### Checklists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Checklist](actions/get-project-checklist.md) | read | Retrieves a project checklist from CompanyCam. |
| [List All Checklists](actions/list-all-checklists.md) | read | Retrieves a list of checklists from CompanyCam. |
| [List Project Checklists](actions/list-project-checklists.md) | read | Retrieve all checklists for a CompanyCam project. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment to Photo](actions/add-comment-to-photo.md) | create |  |
| [Add Comment to Project](actions/add-comment-to-project.md) | create |  |
| [List Photo Comments](actions/list-photo-comments.md) | read |  |
| [List Project Comments](actions/list-project-comments.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves the current company from CompanyCam. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Documents](actions/list-project-documents.md) | read | Retrieves documents from a CompanyCam project. |
| [Upload Project Document](actions/upload-project-document.md) | create | Upload a document to a CompanyCam project. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Add Label to Project](actions/add-label-to-project.md) | create |  |
| [Delete Project Label](actions/delete-project-label.md) | delete | Delete a label from a project by id. |
| [List Project Labels](actions/list-project-labels.md) | read |  |

### Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Add Photo to Project](actions/add-photo-to-project.md) | create | Adds a photo to a CompanyCam project. |
| [Delete Photo](actions/delete-photo.md) | delete |  |
| [Get Photo](actions/get-photo.md) | read |  |
| [List Photos](actions/list-photos.md) | read | Retrieves a list of photos from CompanyCam. |
| [List Project Photos](actions/list-project-photos.md) | read |  |
| [Update Photo](actions/update-photo.md) | update |  |
| [Update Photo Description](actions/update-photo-description.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from CompanyCam. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Project](actions/archive-project.md) | update |  |
| [Create Project](actions/create-project.md) | create | Creates a new project in CompanyCam. |
| [Get Project](actions/get-project.md) | read | Retrieves an existing project from CompanyCam. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from CompanyCam. |
| [Update Project](actions/update-project.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags to Photo](actions/add-tags-to-photo.md) | update |  |
| [List Photo Tags](actions/list-photo-tags.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List All Checklist Templates](actions/list-all-checklist-templates.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Project](actions/add-user-to-project.md) | create | Assign a user to a project. |
| [Create User](actions/create-user.md) | create | Create a new user in CompanyCam. |
| [Delete User](actions/delete-user.md) | delete | Delete an existing user from CompanyCam. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the currently authenticated user from CompanyCam. |
| [Get User](actions/get-user.md) | read | Retrieves an existing user from CompanyCam. |
| [List Project Users](actions/list-project-users.md) | read | Retrieve a list of users assigned to a specified Project. |
| [List Users](actions/list-users.md) | read |  |
| [Remove User from Project](actions/remove-user-from-project.md) | delete | Remove an assigned user from a specified Project. |
| [Update User](actions/update-user.md) | create | Update an existing user in CompanyCam. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video](actions/get-video.md) | read | Returns details for a single video. |
| [List Project Videos](actions/list-project-videos.md) | read | Retrieve videos captured at a specified project. |
| [List Videos](actions/list-videos.md) | read | Returns videos visible to the authenticated user, sorted by capture date (most recent first). |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in CompanyCam. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from CompanyCam. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves an existing webhook from CompanyCam. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from CompanyCam. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in CompanyCam. |

