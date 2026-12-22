# <img src="https://images.mindcloud.co/apps/icons/zipboard-sqaure-logo_1775073442459.png" alt="zipBoard logo" width="28" height="28"> zipBoard: Universal API

Visual collaboration and review platform for collecting feedback, managing projects and files, sharing review links, and tracking issues across digital assets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zipBoard/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zipboard.co
- **Vendor API docs:** https://docs.zipboard.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organizations](actions/get-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/get-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create | Creates a new feedback comment in zipBoard. |
| [Create Response](actions/create-response.md) | create | Creates a new response in zipBoard. |
| [Delete Feedback](actions/delete-feedback.md) | delete | Deletes an existing feedback comment from zipBoard. |
| [Delete Response](actions/delete-response.md) | delete | Deletes an existing response from zipBoard. |
| [Get Feedback](actions/get-feedback.md) | read | Retrieves feedback comments from zipBoard. |
| [Get Responses](actions/get-responses.md) | read | Retrieves responses from zipBoard. |
| [Update Feedback](actions/update-feedback.md) | update | Updates an existing feedback comment in zipBoard. |
| [Update Response](actions/update-response.md) | update | Updates an existing response in zipBoard. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from zipBoard. |
| [Get Organizations](actions/get-organizations.md) | read | Retrieves organizations from zipBoard. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a new file in zipBoard. |
| [Create Review Link](actions/create-review-link.md) | create | Creates a new review link in zipBoard. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from zipBoard. |
| [Delete Review Link](actions/delete-review-link.md) | delete | Deletes an existing review link from zipBoard. |
| [Get Files](actions/get-files.md) | read | Retrieves files from zipBoard. |
| [Get Review Links](actions/get-review-links.md) | read | Retrieves review links from zipBoard. |
| [Update File](actions/update-file.md) | update | Updates an existing file in zipBoard. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in zipBoard. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from zipBoard. |
| [Get Projects](actions/get-projects.md) | read | Retrieves projects from zipBoard. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in zipBoard. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in zipBoard. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from zipBoard. |
| [Get Tasks](actions/get-tasks.md) | read | Retrieves tasks from zipBoard. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in zipBoard. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Collaborators](actions/get-project-collaborators.md) | read | Retrieves project collaborators from zipBoard. |
| [Get User](actions/get-user.md) | read | Retrieves user details from zipBoard. |
| [Get User by ID](actions/get-user-by-id.md) | read | Retrieves a user by ID from zipBoard. |
| [Remove Project Collaborator](actions/remove-project-collaborator.md) | delete | Removes a project collaborator from zipBoard. |
| [Update User](actions/update-user.md) | update | Updates an existing user in zipBoard. |

