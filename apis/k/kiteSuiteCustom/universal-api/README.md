# <img src="https://images.mindcloud.co/apps/icons/kite-suite-icon_1776191617126.png" alt="Kite Suite logo" width="28" height="28"> Kite Suite: Universal API

Kite Suite is a work management and collaboration platform API for workspaces, projects, tasks, documents, forms, chats, dashboards, campaigns, and related workspace resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kiteSuiteCustom/latest
- **Category:** Productivity / Project Management
- **Actions:** 274
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kitesuite.com
- **Vendor API docs:** https://api.kitesuite.com/swagger/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (274)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Create automation condition](actions/create-automation-condition.md) | create |  |
| [Delete a single automation condition by ID](actions/delete-a-single-automation-condition-by-id.md) | delete |  |
| [Get a single automation condition by ID](actions/get-a-single-automation-condition-by-id.md) | read |  |
| [Get all automation conditions](actions/get-all-automation-conditions.md) | read |  |
| [Get all automation histories](actions/get-all-automation-histories.md) | read |  |
| [Update a single automation condition by ID](actions/update-a-single-automation-condition-by-id.md) | update |  |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Add Objects to Whiteboard](actions/add-objects-to-whiteboard.md) | create |  |
| [Create new White Board](actions/create-new-white-board.md) | create |  |
| [Delete WhiteBoard](actions/delete-white-board.md) | delete |  |
| [Get WhiteBoard by Id](actions/get-white-board-by-id.md) | read |  |
| [Get WhiteBoard by project Id](actions/get-white-board-by-project-id.md) | read |  |
| [Get Whiteboard Public URL](actions/get-whiteboard-public-url.md) | read |  |
| [remove Whiteboard Objects](actions/remove-whiteboard-objects.md) | create |  |
| [Undo Whiteboard Object Deletion](actions/undo-whiteboard-object-deletion.md) | update |  |
| [Update Multiple Whiteboard Objects](actions/update-multiple-whiteboard-objects.md) | update |  |
| [Update WhiteBoard](actions/update-white-board.md) | update |  |
| [Update Whiteboard Object](actions/update-whiteboard-object.md) | update |  |
| [Update Whiteboard Object Position](actions/update-whiteboard-object-position.md) | update |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Add or remove leads from a campaign](actions/add-or-remove-leads-from-a-campaign.md) | create |  |
| [Create a new campaign](actions/create-a-new-campaign.md) | create |  |
| [Create a new schedule](actions/create-a-new-schedule.md) | create |  |
| [Create a new sequence](actions/create-a-new-sequence.md) | create |  |
| [Delete a campaign by its ID](actions/delete-a-campaign-by-its-id.md) | delete |  |
| [Delete a schedule by ID](actions/delete-a-schedule-by-id.md) | delete |  |
| [Delete a sequence by ID](actions/delete-a-sequence-by-id.md) | delete |  |
| [Get all campaigns by workspace](actions/get-all-campaigns-by-workspace.md) | read |  |
| [Get campaign analytics](actions/get-campaign-analytics.md) | read |  |
| [Get campaign by ID](actions/get-campaign-by-id.md) | read |  |
| [Get campaigns by account ID](actions/get-campaigns-by-account-id.md) | read |  |
| [Update a campaign by its ID](actions/update-a-campaign-by-its-id.md) | update |  |
| [Update a schedule by ID](actions/update-a-schedule-by-id.md) | update |  |
| [Update a sequence by ID](actions/update-a-sequence-by-id.md) | update |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Api to create a conversation](actions/api-to-create-a-conversation.md) | create |  |
| [Api to delete conversation from worksapce](actions/api-to-delete-conversation-from-worksapce.md) | delete |  |
| [Api to leave from conversation](actions/api-to-leave-from-conversation.md) | create |  |
| [Api to update conversation](actions/api-to-update-conversation.md) | update |  |
| [Get conversations](actions/get-conversations.md) | read |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create |  |
| [Create Custom Field (Drag Endpoint)](actions/create-custom-field-drag-endpoint.md) | create |  |
| [Delete custom Field by Id](actions/delete-custom-field-by-id.md) | delete |  |
| [Get Predefined Field](actions/get-predefined-field.md) | read |  |
| [Get Predefined Fields by project Id](actions/get-predefined-fields-by-project-id.md) | read |  |
| [Reset default custom Field by project Id](actions/reset-default-custom-field-by-project-id.md) | update |  |
| [Update custom Field by Id](actions/update-custom-field-by-id.md) | update |  |
| [Update predefined Field](actions/update-predefined-field.md) | update |  |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Create New Dashboard](actions/create-new-dashboard.md) | create |  |
| [Delete dashboard By dashboard Id](actions/delete-dashboard-by-dashboard-id.md) | delete |  |
| [Delete Widget By Widget Id](actions/delete-widget-by-widget-id.md) | delete |  |
| [drag widget](actions/drag-widget.md) | update |  |
| [Get All Dashboard by User ID](actions/get-all-dashboard-by-user-id.md) | read |  |
| [Get All Dashboard by Workspace ID](actions/get-all-dashboard-by-workspace-id.md) | read |  |
| [Get Dashboard By Dashboard ID](actions/get-dashboard-by-dashboard-id.md) | read |  |
| [Update Dashboard](actions/update-dashboard.md) | update |  |
| [update widget](actions/update-widget.md) | update |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Api to restore page history](actions/api-to-restore-page-history.md) | create |  |
| [Api to update page history](actions/api-to-update-page-history.md) | update |  |
| [Create Document](actions/create-document.md) | create |  |
| [Delete document](actions/delete-document.md) | delete |  |
| [Download document by document ID](actions/download-document-by-document-id.md) | read |  |
| [Get all documents of workspace](actions/get-all-documents-of-workspace.md) | read |  |
| [Get document by document ID](actions/get-document-by-document-id.md) | read |  |
| [Get document by search](actions/get-document-by-search.md) | read |  |
| [Get documents by project ID](actions/get-documents-by-project-id.md) | read |  |
| [Get page history](actions/get-page-history.md) | read |  |
| [Get Public Document by ID](actions/get-public-document-by-id.md) | read |  |
| [Restore document](actions/restore-document.md) | update |  |
| [Update document](actions/update-document.md) | update |  |
| [Update multiple document](actions/update-multiple-document.md) | update |  |

### Epics

| Action | Operation | Description |
| --- | --- | --- |
| [Create epic](actions/create-epic.md) | create |  |
| [Delete Epic](actions/delete-epic.md) | delete |  |
| [Delete Epic comment](actions/delete-epic-comment.md) | delete |  |
| [Get All epic by projectID](actions/get-all-epic-by-project-id.md) | read |  |
| [Get All epic by project key](actions/get-all-epic-by-project-key.md) | read |  |
| [Reorder child issue](actions/reorder-child-issue.md) | update |  |
| [Update Epic](actions/update-epic.md) | update |  |
| [Upload Epic Attachment](actions/upload-epic-attachment.md) | create |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attachment](actions/delete-attachment.md) | create |  |
| [Get all conversations media](actions/get-all-conversations-media.md) | read |  |
| [Upload Attachment](actions/upload-attachment.md) | create |  |
| [Upload form Attachment](actions/upload-form-attachment.md) | create |  |
| [Upload workspace Attachment](actions/upload-workspace-attachment.md) | create |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Add Coupon](actions/add-coupon.md) | create |  |
| [Create form](actions/create-form.md) | create |  |
| [Create Form Condition](actions/create-form-condition.md) | create |  |
| [Create Form Dropbox Action](actions/create-form-dropbox-action.md) | create |  |
| [Create form Element](actions/create-form-element.md) | create |  |
| [Create Form Google Calendar Event](actions/create-form-google-calendar-event.md) | create |  |
| [Create Form Google Drive Action](actions/create-form-google-drive-action.md) | create |  |
| [Create Form Google Sheets Integration](actions/create-form-google-sheets-integration.md) | create |  |
| [Create Form Mailchimp Integration](actions/create-form-mailchimp-integration.md) | create |  |
| [Create Form OneDrive Action](actions/create-form-one-drive-action.md) | create |  |
| [Create Form Salesforce Action](actions/create-form-salesforce-action.md) | create |  |
| [Create Form Theme](actions/create-form-theme.md) | create |  |
| [Delete Coupon](actions/delete-coupon.md) | delete |  |
| [Delete form](actions/delete-form.md) | delete |  |
| [Delete Form Condition](actions/delete-form-condition.md) | delete |  |
| [Delete Form Dropbox Action](actions/delete-form-dropbox-action.md) | delete |  |
| [Delete form element](actions/delete-form-element.md) | delete |  |
| [Delete Form Google Calendar Event](actions/delete-form-google-calendar-event.md) | delete |  |
| [Delete Form Google Drive Action](actions/delete-form-google-drive-action.md) | delete |  |
| [Delete Form OneDrive Action](actions/delete-form-one-drive-action.md) | delete |  |
| [Delete Form Salesforce Action](actions/delete-form-salesforce-action.md) | delete |  |
| [Delete Form Theme](actions/delete-form-theme.md) | delete |  |
| [Drag form Element](actions/drag-form-element.md) | create |  |
| [form submission](actions/form-submission.md) | create |  |
| [Get form by form ID](actions/get-form-by-form-id.md) | read |  |
| [Get form by public key](actions/get-form-by-public-key.md) | read |  |
| [Get Form Element by ID](actions/get-form-element-by-id.md) | read |  |
| [Get Form Integrations by Form ID](actions/get-form-integrations-by-form-id.md) | read |  |
| [Get Form Theme Templates](actions/get-form-theme-templates.md) | read |  |
| [Get forms by project ID](actions/get-forms-by-project-id.md) | read |  |
| [Get Invoice Preview](actions/get-invoice-preview.md) | read |  |
| [Get workspace forms](actions/get-workspace-forms.md) | read |  |
| [Redeem Coupon](actions/redeem-coupon.md) | create |  |
| [Remove Form Integration](actions/remove-form-integration.md) | delete |  |
| [Update Coupon](actions/update-coupon.md) | update |  |
| [Update form](actions/update-form.md) | update |  |
| [Update Form Condition](actions/update-form-condition.md) | update |  |
| [Update Form Design](actions/update-form-design.md) | update |  |
| [Update Form Dropbox Action](actions/update-form-dropbox-action.md) | update |  |
| [Update form Element](actions/update-form-element.md) | update |  |
| [Update Form Google Calendar Event](actions/update-form-google-calendar-event.md) | update |  |
| [Update Form Google Drive Action](actions/update-form-google-drive-action.md) | update |  |
| [Update Form Google Sheets Integration](actions/update-form-google-sheets-integration.md) | update |  |
| [Update Form Mailchimp Integration](actions/update-form-mailchimp-integration.md) | update |  |
| [Update Form OneDrive Action](actions/update-form-one-drive-action.md) | update |  |
| [Update Form payment](actions/update-form-payment.md) | update |  |
| [Update Form Salesforce Action](actions/update-form-salesforce-action.md) | update |  |
| [update form submission](actions/update-form-submission.md) | update |  |
| [Update Form Thank You Page](actions/update-form-thank-you-page.md) | update |  |
| [Update Product Position in Form Element](actions/update-product-position-in-form-element.md) | update |  |
| [update submission](actions/update-submission.md) | update |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [API to create a new Gantt entry](actions/a-pi-to-create-a-new-gantt-entry.md) | create |  |
| [API to update an existing Gantt entry](actions/a-pi-to-update-an-existing-gantt-entry.md) | update |  |
| [Api to create a custom color](actions/api-to-create-a-custom-color.md) | create |  |
| [Api to update custom color](actions/api-to-update-custom-color.md) | update |  |
| [Create Check task](actions/create-check-task.md) | create |  |
| [Create workspace backup](actions/create-workspace-backup.md) | create |  |
| [Delete Field by Id](actions/delete-field-by-id.md) | delete |  |
| [Export All imports by projectID](actions/export-all-imports-by-project-id.md) | read |  |
| [Export All task by projectID](actions/export-all-task-by-project-id.md) | read |  |
| [Get Gantt chart by project ID](actions/get-gantt-chart-by-project-id.md) | read |  |
| [get workspace backup](actions/get-workspace-backup.md) | read |  |
| [Import from Clickup](actions/import-from-clickup.md) | create |  |
| [Import from CSV](actions/import-from-csv.md) | create |  |
| [Import from CSV (Import Endpoint)](actions/import-from-csv-import-endpoint.md) | create |  |
| [Import From Jira](actions/import-from-jira.md) | create |  |
| [Update Field by Id](actions/update-field-by-id.md) | update |  |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create label from project.](actions/create-label-from-project.md) | create |  |
| [delete label from project.](actions/delete-label-from-project.md) | delete |  |
| [Update label from project.](actions/update-label-from-project.md) | update |  |
| [update meeting .](actions/update-meeting.md) | update |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create new list in project](actions/create-new-list-in-project.md) | create |  |
| [Delete List By ID](actions/delete-list-by-id.md) | delete |  |
| [Get List By Project ID](actions/get-list-by-project-id.md) | read |  |
| [move List position](actions/move-list-position.md) | create |  |
| [Update task List from one to another](actions/update-task-list-from-one-to-another.md) | update |  |
| [Update the ListName](actions/update-the-list-name.md) | update |  |

### Meetings

| Action | Operation | Description |
| --- | --- | --- |
| [Create meeting in workspace.](actions/create-meeting-in-workspace.md) | create |  |
| [delete meeting .](actions/delete-meeting.md) | delete |  |
| [Get Meeting.](actions/get-meeting.md) | read |  |
| [Get user's meeting in current workspace.](actions/get-users-meeting-in-current-workspace.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Api to delete message from group](actions/api-to-delete-message-from-group.md) | delete |  |
| [Api to send message to Project Group](actions/api-to-send-message-to-project-group.md) | create |  |
| [Api to update message from conversation](actions/api-to-update-message-from-conversation.md) | update |  |
| [Create a new communication draft](actions/create-a-new-communication-draft.md) | create |  |
| [Delete multiple communications.](actions/delete-multiple-communications.md) | create |  |
| [Get communication](actions/get-communication.md) | read |  |
| [Get communications of a specific thread.](actions/get-communications-of-a-specific-thread.md) | read |  |
| [Get messages based on pagination](actions/get-messages-based-on-pagination.md) | read |  |
| [Send Email through app](actions/send-email-through-app.md) | create |  |
| [Track email link clicks and redirect to the target link.](actions/track-email-link-clicks-and-redirect-to-the-target-link.md) | read |  |
| [Track email open status through a tracking pixel.](actions/track-email-open-status-through-a-tracking-pixel.md) | read |  |
| [Unsubscribe from communication emails.](actions/unsubscribe-from-communication-emails.md) | read |  |
| [Update communication](actions/update-communication.md) | update |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Get notification by user Id](actions/get-notification-by-user-id.md) | read |  |
| [Update notification of user](actions/update-notification-of-user.md) | update |  |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create |  |
| [Delete page](actions/delete-page.md) | delete |  |
| [Drag page](actions/drag-page.md) | create |  |
| [Duplicate Page](actions/duplicate-page.md) | create |  |
| [Get page by page ID](actions/get-page-by-page-id.md) | read |  |
| [Move page to another document](actions/move-page-to-another-document.md) | create |  |
| [Update page](actions/update-page.md) | update |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Members to project.](actions/add-members-to-project.md) | create |  |
| [Check project key to workspace.](actions/check-project-key-to-workspace.md) | read |  |
| [Create new project](actions/create-new-project.md) | create |  |
| [Delete project by id](actions/delete-project-by-id.md) | delete |  |
| [Get all project data by project Id](actions/get-all-project-data-by-project-id.md) | read |  |
| [Get project by Id](actions/get-project-by-id.md) | read |  |
| [Get project list fields.](actions/get-project-list-fields.md) | read |  |
| [Get projects by owner Id](actions/get-projects-by-owner-id.md) | read |  |
| [Get projects by ProjectLeader Id](actions/get-projects-by-project-leader-id.md) | read |  |
| [Get projects,lists,epics by workspace Id](actions/get-projectslistsepics-by-workspace-id.md) | read |  |
| [Get projects,lists,sprints,epics by workspace Id](actions/get-projectslistssprintsepics-by-workspace-id.md) | read |  |
| [Get trashed project lists.](actions/get-trashed-project-lists.md) | read |  |
| [Remove member from project.](actions/remove-member-from-project.md) | delete |  |
| [Restore project](actions/restore-project.md) | create |  |
| [Update member's role to project.](actions/update-members-role-to-project.md) | update |  |
| [Update Multiple Members to project.](actions/update-multiple-members-to-project.md) | update |  |
| [Update Project](actions/update-project.md) | update |  |
| [Update project list fields.](actions/update-project-list-fields.md) | update |  |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [Create new release](actions/create-new-release.md) | create |  |
| [Delete Release](actions/delete-release.md) | delete |  |
| [Get Release by Id](actions/get-release-by-id.md) | read |  |
| [Get Release by project Id](actions/get-release-by-project-id.md) | read |  |
| [Update Release](actions/update-release.md) | update |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Sprint activity data by project Id](actions/get-all-sprint-activity-data-by-project-id.md) | read |  |
| [Get specified report data by projectId](actions/get-specified-report-data-by-project-id.md) | read |  |
| [sync data by project Id](actions/sync-data-by-project-id.md) | create |  |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Add New Project Roles](actions/add-new-project-roles.md) | create |  |
| [Add new role in workspace](actions/add-new-role-in-workspace.md) | create |  |
| [Delete Project Role By Role Id](actions/delete-project-role-by-role-id.md) | delete |  |
| [Delete workspace roles by role ID](actions/delete-workspace-roles-by-role-id.md) | delete |  |
| [Get All Default Project Roles](actions/get-all-default-project-roles.md) | read |  |
| [Get all workspace roles](actions/get-all-workspace-roles.md) | read |  |
| [Get Project Roles By Project ID](actions/get-project-roles-by-project-id.md) | read |  |
| [Get Project Roles By User ID](actions/get-project-roles-by-user-id.md) | read |  |
| [Get workspace roles by tenant ID](actions/get-workspace-roles-by-tenant-id.md) | read |  |
| [Update Role](actions/update-role.md) | update |  |
| [Update workspace roles by role ID](actions/update-workspace-roles-by-role-id.md) | update |  |

### Sprints

| Action | Operation | Description |
| --- | --- | --- |
| [Add New Sprint](actions/add-new-sprint.md) | create |  |
| [Complete Sprint By Sprint Id](actions/complete-sprint-by-sprint-id.md) | create |  |
| [Delete Sprint By Sprint Id](actions/delete-sprint-by-sprint-id.md) | delete |  |
| [Get completed sprints by projectID.](actions/get-completed-sprints-by-project-id.md) | read |  |
| [Get sprint by ID.](actions/get-sprint-by-id.md) | read |  |
| [Get sprints by project ID](actions/get-sprints-by-project-id.md) | read |  |
| [Update Sprint](actions/update-sprint.md) | update |  |
| [Update Tasks in sprint](actions/update-tasks-in-sprint.md) | update |  |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read |  |
| [Get Plan By ID](actions/get-plan-by-id.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [change parent of a task by task Id](actions/change-parent-of-a-task-by-task-id.md) | update |  |
| [clone task](actions/clone-task.md) | create |  |
| [Create sub task](actions/create-sub-task.md) | create |  |
| [Create task](actions/create-task.md) | create |  |
| [Delete comments](actions/delete-comments.md) | delete |  |
| [Delete spents](actions/delete-spents.md) | delete |  |
| [Delete task](actions/delete-task.md) | delete |  |
| [Get All sub task by project ID](actions/get-all-sub-task-by-project-id.md) | read |  |
| [Get All task by project ID](actions/get-all-task-by-project-id.md) | read |  |
| [Get task by assignee ID](actions/get-task-by-assignee-id.md) | read |  |
| [Get task by serial number.](actions/get-task-by-serial-number.md) | read |  |
| [Get task by task ID](actions/get-task-by-task-id.md) | read |  |
| [Get trash task by ID](actions/get-trash-task-by-id.md) | read |  |
| [move task](actions/move-task.md) | create |  |
| [Reorder sub task by sub task Id](actions/reorder-sub-task-by-sub-task-id.md) | update |  |
| [update multiple tasks](actions/update-multiple-tasks.md) | update |  |
| [Update task by Id](actions/update-task-by-id.md) | update |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Create new Team](actions/create-new-team.md) | create |  |
| [Delete Team](actions/delete-team.md) | delete |  |
| [Get Team by Id](actions/get-team-by-id.md) | read |  |
| [Update Team](actions/update-team.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User By Id](actions/get-user-by-id-get-api-v1-user-id.md) | read |  |
| [Get User By workspace ID](actions/get-user-by-workspace-idget-api-v1-user-workspace-id.md) | read |  |
| [Update User Avatar By ID](actions/update-user-avatar-by-idpatch-api-v1-user-avatar-id.md) | update |  |
| [Update User By ID](actions/update-user-by-idpatch-api-v1-user-id.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create directory](actions/create-directory.md) | create |  |
| [Delete Directory](actions/delete-directory.md) | delete |  |
| [Get all Directories of workspace](actions/get-all-directories-of-workspace.md) | read |  |
| [Get Directory by Id](actions/get-directory-by-id.md) | read |  |
| [Sync directory](actions/sync-directory.md) | create |  |
| [Update Directory](actions/update-directory.md) | update |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Add members in workspace.](actions/add-members-in-workspace.md) | create |  |
| [Check Workspace Key Existence](actions/check-workspace-key-existence.md) | create |  |
| [Create workspace](actions/create-workspace.md) | create |  |
| [Get workspaces by user ID](actions/get-workspaces-by-user-id.md) | read |  |
| [Remove member in workspace.](actions/remove-member-in-workspace.md) | delete |  |
| [Search All Data in Workspace](actions/search-all-data-in-workspace.md) | read |  |
| [Update multiple members in workspace.](actions/update-multiple-members-in-workspace.md) | update |  |
| [Update role in workspace by workspace Id.](actions/update-role-in-workspace-by-workspace-id.md) | update |  |
| [Update workspace](actions/update-workspace.md) | update |  |
| [Update Workspace Avatar](actions/update-workspace-avatar.md) | update |  |

