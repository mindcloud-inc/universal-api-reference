# <img src="https://images.mindcloud.co/apps/icons/shuffler_1775750718406.png" alt="Shuffler logo" width="28" height="28"> Shuffler: Universal API

Official Shuffle API integration for workflows, executions, datastore, files, notifications, organizations, schedules, hooks, apps, and authentication management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shuffler/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 56
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shuffler.io
- **Vendor API docs:** https://shuffler.io/docs/API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Apps](actions/list-apps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (56)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Generate API Key](actions/generate-api-key.md) | create | Creates an API key in Shuffler. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from Shuffler. |
| [Search Apps](actions/search-apps.md) | read | Finds apps in Shuffler by search query. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Categories](actions/list-active-categories.md) | read | Retrieves active categories from Shuffler. |
| [Run Category Action](actions/run-category-action.md) | create | Creates a category action run in Shuffler. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Configure App Authentication](actions/configure-app-authentication.md) | update | Updates an app authentication in Shuffler. |
| [Create App Authentication](actions/create-app-authentication.md) | create | Creates an app authentication in Shuffler. |
| [Delete App Authentication](actions/delete-app-authentication.md) | delete | Deletes an app authentication from Shuffler. |
| [List App Authentications](actions/list-app-authentications.md) | read | Retrieves app authentications from Shuffler. |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from Shuffler. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a file in Shuffler. |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Shuffler. |
| [Download File](actions/download-file.md) | read | Retrieves file content from Shuffler. |
| [Edit File](actions/edit-file.md) | update | Updates an existing file in Shuffler. |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves file metadata from Shuffler. |
| [List Files](actions/list-files.md) | read | Retrieves files from Shuffler. |
| [List Files in Namespace](actions/list-files-in-namespace.md) | read | Retrieves files in a Shuffler namespace. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Set Datastore Keys](actions/bulk-set-datastore-keys.md) | create | Creates multiple datastore keys in Shuffler. |
| [Delete Datastore Key](actions/delete-datastore-key.md) | delete | Deletes a datastore key from Shuffler. |
| [Get Datastore Key](actions/get-datastore-key.md) | read | Retrieves a datastore key from Shuffler. |
| [List Datastore Keys](actions/list-datastore-keys.md) | read | Retrieves datastore keys from Shuffler. |
| [Set Datastore Key](actions/set-datastore-key.md) | create | Creates a datastore key in Shuffler. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Increment Custom Stat](actions/increment-custom-stat.md) | create | Increments a custom stat in Shuffler. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Notifications](actions/clear-notifications.md) | update | Marks all notifications as read in Shuffler. |
| [Create Notification](actions/create-notification.md) | create | Creates a notification in Shuffler. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Shuffler. |
| [Mark Notification Read](actions/mark-notification-read.md) | update | Marks a notification as read in Shuffler. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Change Current Organization](actions/change-current-organization.md) | update | Updates the current organization in Shuffler. |
| [Create Suborganization](actions/create-suborganization.md) | create | Creates a suborganization in Shuffler. |
| [Delete Organization](actions/delete-organization.md) | delete | Deletes an existing organization from Shuffler. |
| [Generate SSO Login Link](actions/generate-sso-login-link.md) | create | Creates an SSO login link in Shuffler. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Shuffler. |
| [Invite User to Organization](actions/invite-user-to-organization.md) | create | Creates an organization invitation in Shuffler. |
| [List Child Organizations](actions/list-child-organizations.md) | read | Retrieves child organizations from Shuffler. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Shuffler. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Shuffler. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Stats](actions/get-organization-stats.md) | read | Retrieves organization stats from Shuffler. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Workflow Schedule](actions/delete-workflow-schedule.md) | delete | Deletes a workflow schedule from Shuffler. |
| [List Workflow Schedules](actions/list-workflow-schedules.md) | read | Retrieves workflow schedules from Shuffler. |
| [Schedule Workflow](actions/schedule-workflow.md) | create | Creates a workflow schedule in Shuffler. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deactivates an existing user in Shuffler. |
| [Get Users](actions/get-users.md) | read | Retrieves users from Shuffler. |
| [Register User](actions/register-user.md) | create | Creates a user in Shuffler. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Shuffler. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Shuffler. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Shuffler. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Abort Workflow Execution](actions/abort-workflow-execution.md) | update | Aborts a workflow execution in Shuffler. |
| [Execute Workflow](actions/execute-workflow.md) | create | Creates a workflow execution in Shuffler. |
| [Get Execution Results](actions/get-execution-results.md) | read | Retrieves execution results from Shuffler. |
| [List Workflow Executions](actions/list-workflow-executions.md) | read | Retrieves workflow executions from Shuffler. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in Shuffler. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes an existing workflow from Shuffler. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from Shuffler. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Shuffler. |
| [Update Workflow](actions/update-workflow.md) | update | Updates an existing workflow in Shuffler. |
| [Upload Remote Workflows](actions/upload-remote-workflows.md) | create | Uploads remote workflows to Shuffler. |

