# <img src="https://images.mindcloud.co/apps/icons/formio-square-icon_1775747009489.png" alt="Form.io logo" width="28" height="28"> Form.io: Universal API

Admin API wrapper for Form.io projects, forms, roles, and submissions using a project API key sent on the x-token header.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formio/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://form.io
- **Vendor API docs:** https://help.form.io/developers/introduction/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project](actions/get-project.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formio/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in your Form.io project. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from your Form.io project. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from your Form.io project. |
| [List Forms](actions/list-forms-all.md) | read | Retrieves forms from your Form.io project. |
| [Search Forms](actions/search-forms.md) | read | Finds forms in Form.io by title pattern. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in your Form.io project. |

### Form Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Action](actions/create-form-action.md) | create | Creates a new form action in your Form.io project. |
| [Delete Form Action](actions/delete-form-action.md) | delete | Deletes an existing form action from your Form.io project. |
| [Get Form Action](actions/get-form-action.md) | read | Retrieves a form action from your Form.io project. |
| [List Form Actions](actions/list-form-actions.md) | read | Retrieves actions for a form in Form.io. |
| [Update Form Action](actions/update-form-action.md) | update | Updates an existing form action in your Form.io project. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Admin Submission](actions/create-admin-submission.md) | create | Creates a new admin submission in your Form.io project. |
| [Create Form Submission](actions/create-form-submission.md) | create | Creates a new form submission in your Form.io project. |
| [Create User Submission](actions/create-user-submission.md) | create | Creates a new user submission in your Form.io project. |
| [Delete Admin Submission](actions/delete-admin-submission.md) | delete | Deletes an existing admin submission from your Form.io project. |
| [Delete Form Submission](actions/delete-form-submission.md) | delete | Deletes an existing form submission from your Form.io project. |
| [Delete User Submission](actions/delete-user-submission.md) | delete | Deletes an existing user submission from your Form.io project. |
| [Get Admin Submission](actions/get-admin-submission.md) | read | Retrieves an admin submission from your Form.io project. |
| [Get Form Submission](actions/get-form-submission.md) | read | Retrieves a form submission from your Form.io project. |
| [Get User Submission](actions/get-user-submission.md) | read | Retrieves a user submission from your Form.io project. |
| [List Admin Submissions](actions/list-admin-submissions.md) | read | Retrieves admin submissions from your Form.io project. |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves submissions for a form in Form.io. |
| [List User Submissions](actions/list-user-submissions.md) | read | Retrieves user submissions from your Form.io project. |
| [Update Admin Submission](actions/update-admin-submission.md) | update | Updates an existing admin submission in your Form.io project. |
| [Update Form Submission](actions/update-form-submission.md) | update | Updates an existing form submission in your Form.io project. |
| [Update User Submission](actions/update-user-submission.md) | update | Updates an existing user submission in your Form.io project. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves details for your Form.io project. |

### Project Access

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Access](actions/get-project-access.md) | read | Retrieves project access details from Form.io. |

### Project Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Token](actions/get-project-token.md) | read | Retrieves the token for your Form.io project. |

### Resource Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Resource Forms](actions/list-resource-forms.md) | read | Retrieves resource forms from your Form.io project. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a new role in your Form.io project. |
| [Get Role](actions/get-role.md) | read | Retrieves a role from your Form.io project. |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from your Form.io project. |
| [Search Roles](actions/search-roles.md) | read | Finds roles in Form.io by title pattern. |
| [Update Role](actions/update-role.md) | update | Updates an existing role in your Form.io project. |

### Standard Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Standard Forms](actions/list-standard-forms.md) | read | Retrieves standard forms from your Form.io project. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in your Form.io project. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from your Form.io project. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from your Form.io project. |

