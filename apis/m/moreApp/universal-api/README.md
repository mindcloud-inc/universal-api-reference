# <img src="https://images.mindcloud.co/apps/icons/unnamed-2_1774030146573.png" alt="MoreApp logo" width="28" height="28"> MoreApp: Universal API

MoreApp integration for forms, tasks, files, reports, and webhooks using API key authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moreApp/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 90
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://moreapp.com
- **Vendor API docs:** https://docs.moreapp.com/docs/developer-docs/ZG9jOjQ2NDA2-introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download Submission File](actions/download-submission-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/download-submission-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "fileId": "string"
  }
}'
```

## Actions (90)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Customer](actions/retrieve-customer.md) | read | Retrieves a customer from MoreApp. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read | Retrieves webhook events from MoreApp. |
| [Retrieve Webhook Event](actions/retrieve-webhook-event.md) | read | Retrieves a webhook event from MoreApp. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a folder from MoreApp. |
| [Update Folder Property](actions/update-folder-property.md) | update | Updates a folder property in MoreApp. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Add Form To Folder](actions/add-form-to-folder.md) | update | Adds a form to a folder in MoreApp. |
| [Create Form](actions/create-form.md) | create | Creates a form in MoreApp. |
| [Create Template](actions/create-template.md) | create | Creates a template in MoreApp. |
| [Find Forms](actions/find-forms.md) | read | Finds forms in MoreApp. |
| [Find Templates](actions/find-templates.md) | read | Finds templates in MoreApp. |
| [Mark Form As Trash](actions/mark-form-as-trash.md) | delete | Marks a form as trash in MoreApp. |
| [Mark Template As Trash](actions/mark-template-as-trash.md) | delete | Marks a template as trash in MoreApp. |
| [Move Form To Folder](actions/move-form-to-folder.md) | update | Moves a form to a folder in MoreApp. |
| [Move Form To Position](actions/move-form-to-position.md) | update | Moves a form to a folder position in MoreApp. |
| [Patch Form](actions/patch-form.md) | update | Updates specific form properties in MoreApp. |
| [Patch Template](actions/patch-template.md) | update | Updates specific template properties in MoreApp. |
| [Remove Form From Folder](actions/remove-form-from-folder.md) | update | Removes a form from a folder in MoreApp. |
| [Restore Form To Active](actions/restore-form-to-active.md) | update | Restores a form to active in MoreApp. |
| [Restore Template To Active](actions/restore-template-to-active.md) | update | Restores a template to active in MoreApp. |
| [Retrieve Form](actions/retrieve-form.md) | read | Retrieves a form from MoreApp. |
| [Retrieve Template](actions/retrieve-template.md) | read | Retrieves a template from MoreApp. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Group](actions/add-user-to-group.md) | update | Adds a user to a group in MoreApp. |
| [Create Group](actions/create-group.md) | create | Creates a group in MoreApp. |
| [Delete Group](actions/delete-group.md) | delete | Deletes a group from MoreApp. |
| [List Group Users](actions/list-group-users.md) | read | Retrieves users in a MoreApp group. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from MoreApp. |
| [Remove User From Group](actions/remove-user-from-group.md) | update | Removes a user from a group in MoreApp. |
| [Retrieve Group](actions/retrieve-group.md) | read | Retrieves a group from MoreApp. |
| [Update Group](actions/update-group.md) | update | Updates a group in MoreApp. |
| [Update Group Grant](actions/update-group-grant.md) | update | Updates a group's grants in MoreApp. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscriber](actions/create-webhook-subscriber.md) | create | Creates a webhook subscriber in MoreApp. |
| [Delete Webhook Subscriber](actions/delete-webhook-subscriber.md) | delete | Deletes a webhook subscriber from MoreApp. |
| [List Webhook Subscribers](actions/list-webhook-subscribers.md) | read | Retrieves webhook subscribers from MoreApp. |
| [Retrieve Webhook Subscriber](actions/retrieve-webhook-subscriber.md) | read | Retrieves a webhook subscriber from MoreApp. |
| [Update Webhook Subscriber](actions/update-webhook-subscriber.md) | update | Updates a webhook subscriber in MoreApp. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Task](actions/complete-task.md) | update | Completes a task in MoreApp. |
| [Create Task](actions/create-task.md) | create | Creates a task in MoreApp. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from MoreApp. |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a task from MoreApp. |
| [Revoke Task](actions/revoke-task.md) | update | Revokes a task in MoreApp. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Invite To Group](actions/add-invite-to-group.md) | update |  |
| [Copy Form Version To Folder](actions/copy-form-version-to-folder.md) | update | Copies a form version to a folder in MoreApp. |
| [Create Datasource](actions/create-datasource.md) | create | Creates a datasource in MoreApp. |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in MoreApp. |
| [Create Form Version](actions/create-form-version.md) | create | Creates a form version in MoreApp. |
| [Create Role](actions/create-role.md) | create | Creates a role in MoreApp. |
| [Create Template Version](actions/create-template-version.md) | create |  |
| [Delete Datasource](actions/delete-datasource.md) | delete | Deletes a datasource from MoreApp. |
| [Delete Form Version](actions/delete-form-version.md) | delete | Deletes a form version from MoreApp. |
| [Delete Role](actions/delete-role.md) | delete | Deletes a role from MoreApp. |
| [Delete Submission](actions/delete-submission.md) | delete | Deletes a submission from MoreApp. |
| [Delete Template Version](actions/delete-template-version.md) | delete |  |
| [Download Submission File](actions/download-submission-file.md) | read | Downloads a submission file from MoreApp. |
| [Finalize Form Version](actions/finalize-form-version.md) | update | Finalizes a form version for publishing in MoreApp. |
| [Finalize Template Version](actions/finalize-template-version.md) | update |  |
| [Get Form Template](actions/get-form-template.md) | read | Retrieves a form template from MoreApp. |
| [Get Invite Grants](actions/get-invite-grants.md) | read | Retrieves grants for an invite from MoreApp. |
| [Get Submission](actions/get-submission.md) | read | Retrieves a submission from MoreApp. |
| [Invite User](actions/invite-user.md) | create | Invites a user to MoreApp. |
| [List Datasources](actions/list-datasources.md) | read | Retrieves datasources from MoreApp. |
| [List Exportable Fields](actions/list-exportable-fields.md) | read | Retrieves exportable submission fields from MoreApp. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from MoreApp. |
| [List Form Versions](actions/list-form-versions.md) | read | Retrieves form versions from MoreApp. |
| [List Invites](actions/list-invites.md) | read | Retrieves invites from MoreApp. |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from MoreApp. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submissions from MoreApp. |
| [List Template Versions](actions/list-template-versions.md) | read | Retrieves template versions from MoreApp. |
| [List Webhook Invocations](actions/list-webhook-invocations.md) | read | Retrieves webhook invocations from MoreApp. |
| [Remove Invite From Group](actions/remove-invite-from-group.md) | update |  |
| [Resend Invite](actions/resend-invite.md) | update | Resends an invite in MoreApp. |
| [Resend Submission](actions/resend-submission.md) | update | Resends a submission in MoreApp. |
| [Retrieve Datasource](actions/retrieve-datasource.md) | read | Retrieves a datasource from MoreApp. |
| [Retrieve Folder](actions/retrieve-folder.md) | read | Retrieves a folder from MoreApp. |
| [Retrieve Form Version](actions/retrieve-form-version.md) | read | Retrieves a form version from MoreApp. |
| [Retrieve Role](actions/retrieve-role.md) | read | Retrieves a role from MoreApp. |
| [Retrieve Template Version](actions/retrieve-template-version.md) | read | Retrieves a template version from MoreApp. |
| [Revoke Invite](actions/revoke-invite.md) | delete | Revokes an invite in MoreApp. |
| [Schedule Export](actions/schedule-export.md) | create | Schedules a submission export in MoreApp. |
| [Update Datasource](actions/update-datasource.md) | update | Updates a datasource in MoreApp. |
| [Update Form Version](actions/update-form-version.md) | update | Updates a form version in MoreApp. |
| [Update Invite](actions/update-invite.md) | update | Updates an invite in MoreApp. |
| [Update Invite Grant](actions/update-invite-grant.md) | update | Updates an invite's grants in MoreApp. |
| [Update Role](actions/update-role.md) | update | Updates a role in MoreApp. |
| [Update Template Version](actions/update-template-version.md) | update |  |
| [Validate Form Version](actions/validate-form-version.md) | update | Validates a form version in MoreApp. |
| [Validate Template Version](actions/validate-template-version.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Grants](actions/get-user-grants.md) | read | Retrieves a user's grants from MoreApp. |
| [List Users](actions/list-users.md) | read | Retrieves users from MoreApp. |
| [Remove User](actions/remove-user.md) | delete | Removes a user from MoreApp. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from MoreApp. |

