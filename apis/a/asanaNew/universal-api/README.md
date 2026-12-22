# <img src="https://images.mindcloud.co/apps/icons/asana_1782739178620.png" alt="Asana logo" width="28" height="28"> Asana: Universal API

Connect Asana to read and manage workspaces, projects, tasks, users, and teams through the official Asana REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/asanaNew/latest
- **Category:** Productivity / Project Management
- **Actions:** 168
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://asana.com/
- **Vendor API docs:** https://developers.asana.com/reference/rest-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get multiple workspaces](actions/get-multiple-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/get-multiple-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (168)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete an attachment](actions/delete-an-attachment.md) | delete | Deletes an attachment from Asana. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Add a portfolio item](actions/add-a-portfolio-item.md) | create | Adds an item to a portfolio in Asana. |
| [Add a supporting goal relationship](actions/add-a-supporting-goal-relationship.md) | create | Adds a supporting goal relationship in Asana. |
| [Create a status update](actions/create-a-status-update.md) | create | Creates a status update in Asana. |
| [Create an enum option](actions/create-an-enum-option.md) | create | Creates an enum option in Asana. |
| [Delete a status update](actions/delete-a-status-update.md) | delete | Deletes a status update from Asana. |
| [Delete a webhook](actions/delete-a-webhook.md) | delete | Deletes a webhook from Asana. |
| [Get a goal](actions/get-a-goal.md) | read | Retrieves a goal from Asana. |
| [Get a portfolio's custom fields](actions/get-a-portfolios-custom-fields.md) | read | Retrieves a portfolio's custom fields from Asana. |
| [Get a time period](actions/get-a-time-period.md) | read | Retrieves a time period from Asana. |
| [Get a workspace membership](actions/get-a-workspace-membership.md) | read | Retrieves a workspace membership from Asana. |
| [Get a workspace's custom fields](actions/get-a-workspaces-custom-fields.md) | read | Retrieves a workspace's custom fields from Asana. |
| [Get events on a resource](actions/get-events-on-a-resource.md) | read | Retrieves events for a resource from Asana. |
| [Get multiple portfolio memberships](actions/get-multiple-portfolio-memberships.md) | read | Retrieves portfolio memberships from Asana. |
| [Get teams in a workspace](actions/get-teams-in-a-workspace.md) | read | Retrieves teams in an Asana workspace. |
| [Remove a user from a workspace or organization](actions/remove-a-user-from-a-workspace-or-organization.md) | create | Removes a user from an Asana workspace or organization. |
| [Remove users from a portfolio](actions/remove-users-from-a-portfolio.md) | create | Removes users from an Asana portfolio. |
| [Search tasks in a workspace](actions/search-tasks-in-a-workspace.md) | read | Finds tasks in an Asana workspace. |
| [Update a goal metric](actions/update-a-goal-metric.md) | create | Updates a goal metric in Asana. |
| [Update a goal relationship](actions/update-a-goal-relationship.md) | update | Updates a goal relationship in Asana. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add a collaborator to a goal](actions/add-a-collaborator-to-a-goal.md) | update | Adds a collaborator to a goal in Asana. |
| [Add a custom field to a portfolio](actions/add-a-custom-field-to-a-portfolio.md) | update | Adds a custom field to a portfolio in Asana. |
| [Add a custom field to a project](actions/add-a-custom-field-to-a-project.md) | update | Adds a custom field to a project in Asana. |
| [Add a project to a task](actions/add-a-project-to-a-task.md) | create | Adds a project to a task in Asana. |
| [Add a tag to a task](actions/add-a-tag-to-a-task.md) | update | Adds a tag to a task in Asana. |
| [Add a user to a team](actions/add-a-user-to-a-team.md) | create | Adds a user to a team in Asana. |
| [Add a user to a workspace or organization](actions/add-a-user-to-a-workspace-or-organization.md) | create | Adds a user to an Asana workspace or organization. |
| [Add followers to a task](actions/add-followers-to-a-task.md) | create | Adds followers to a task in Asana. |
| [Add task to section](actions/add-task-to-section.md) | update | Adds a task to a section in Asana. |
| [Add users to a portfolio](actions/add-users-to-a-portfolio.md) | create | Adds users to a portfolio in Asana. |
| [Add users to a project](actions/add-users-to-a-project.md) | create | Adds users to a project in Asana. |
| [Create a custom field](actions/create-a-custom-field.md) | create | Creates a custom field in Asana. |
| [Create a goal](actions/create-a-goal.md) | create | Creates a goal in Asana. |
| [Create a goal metric](actions/create-a-goal-metric.md) | update | Creates a goal metric in Asana. |
| [Create a membership](actions/create-a-membership.md) | create | Creates a membership for an object in Asana. |
| [Create a portfolio](actions/create-a-portfolio.md) | create | Creates a portfolio in Asana. |
| [Create a project](actions/create-a-project.md) | create | Creates a project in Asana. |
| [Create a project brief](actions/create-a-project-brief.md) | create | Creates a project brief in Asana. |
| [Create a project in a team](actions/create-a-project-in-a-team.md) | create | Creates a project in an Asana team. |
| [Create a project in a workspace](actions/create-a-project-in-a-workspace.md) | create | Creates a project in an Asana workspace. |
| [Create a section in a project](actions/create-a-section-in-a-project.md) | create | Creates a section in a project in Asana. |
| [Create a story on a task](actions/create-a-story-on-a-task.md) | create | Creates a story on a task in Asana. |
| [Create a tag](actions/create-a-tag.md) | create | Creates a tag in Asana. |
| [Create a tag in a workspace](actions/create-a-tag-in-a-workspace.md) | create | Creates a tag in an Asana workspace. |
| [Create a task](actions/create-a-task.md) | create | Creates a task in Asana. |
| [Create a team](actions/create-a-team.md) | create | Creates a team in Asana. |
| [Create an organization export request](actions/create-an-organization-export-request.md) | create | Creates an organization export request in Asana. |
| [Delete a custom field](actions/delete-a-custom-field.md) | delete | Deletes a custom field from Asana. |
| [Delete a goal](actions/delete-a-goal.md) | delete | Deletes a goal from Asana. |
| [Delete a portfolio](actions/delete-a-portfolio.md) | delete | Deletes a portfolio from Asana. |
| [Delete a project](actions/delete-a-project.md) | delete | Deletes a project from Asana. |
| [Delete a project status](actions/delete-a-project-status.md) | delete | Deletes a project status from Asana. |
| [Delete a section](actions/delete-a-section.md) | delete | Deletes a section from Asana. |
| [Delete a story](actions/delete-a-story.md) | delete | Deletes a story from Asana. |
| [Delete a tag](actions/delete-a-tag.md) | delete | Deletes a tag from Asana. |
| [Delete a task](actions/delete-a-task.md) | delete | Deletes a task from Asana. |
| [Duplicate a project](actions/duplicate-a-project.md) | create | Duplicates a project in Asana. |
| [Establish a webhook](actions/establish-a-webhook.md) | create | Creates a webhook in Asana. |
| [Get a custom field](actions/get-a-custom-field.md) | read | Retrieves a custom field from Asana. |
| [Get a goal relationship](actions/get-a-goal-relationship.md) | read | Retrieves a goal relationship from Asana. |
| [Get a job by id](actions/get-a-job-by-id.md) | read | Retrieves a job from Asana. |
| [Get a portfolio](actions/get-a-portfolio.md) | read | Retrieves a portfolio from Asana. |
| [Get a portfolio membership](actions/get-a-portfolio-membership.md) | read | Retrieves a portfolio membership from Asana. |
| [Get a project](actions/get-a-project.md) | read | Retrieves a project from Asana. |
| [Get a project brief](actions/get-a-project-brief.md) | read | Retrieves a project brief from Asana. |
| [Get a project status](actions/get-a-project-status.md) | read | Retrieves a project status from Asana. |
| [Get a project template](actions/get-a-project-template.md) | read | Retrieves a project template from Asana. |
| [Get a project's custom fields](actions/get-a-projects-custom-fields.md) | read | Retrieves a project's custom fields from Asana. |
| [Get a status update](actions/get-a-status-update.md) | read | Retrieves a status update from Asana. |
| [Get a tag](actions/get-a-tag.md) | read | Retrieves a tag from Asana. |
| [Get a task](actions/get-a-task.md) | read | Retrieves a task from Asana. |
| [Get a task's tags](actions/get-a-tasks-tags.md) | read | Retrieves a task's tags from Asana. |
| [Get a team](actions/get-a-team.md) | read | Retrieves a team from Asana. |
| [Get a team membership](actions/get-a-team-membership.md) | read | Retrieves a team membership from Asana. |
| [Get a team's project templates](actions/get-a-teams-project-templates.md) | read | Retrieves a team's project templates from Asana. |
| [Get a user task list](actions/get-a-user-task-list.md) | read | Retrieves a user task list from Asana. |
| [Get a user's favorites](actions/get-a-users-favorites.md) | read | Retrieves a user's favorites from Asana. |
| [Get a webhook](actions/get-a-webhook.md) | read | Retrieves a webhook from Asana. |
| [Get a workspace](actions/get-a-workspace.md) | read | Retrieves a workspace from Asana. |
| [Get all projects in a workspace](actions/get-all-projects-in-a-workspace.md) | read | Retrieves all projects in an Asana workspace. |
| [Get an attachment](actions/get-an-attachment.md) | read | Retrieves an attachment from Asana. |
| [Get attachments from an object](actions/get-attachments-from-an-object.md) | read | Retrieves attachments for an object from Asana. |
| [Get audit log events](actions/get-audit-log-events.md) | read | Retrieves audit log events from Asana. |
| [Get dependencies from a task](actions/get-dependencies-from-a-task.md) | read | Retrieves dependencies for a task from Asana. |
| [Get dependents from a task](actions/get-dependents-from-a-task.md) | read | Retrieves dependents for a task from Asana. |
| [Get details on an org export request](actions/get-details-on-an-org-export-request.md) | read | Retrieves an organization export request from Asana. |
| [Get goal relationships](actions/get-goal-relationships.md) | read | Retrieves goal relationships from Asana. |
| [Get goals](actions/get-goals.md) | read | Retrieves goals from Asana. |
| [Get memberships from a portfolio](actions/get-memberships-from-a-portfolio.md) | read | Retrieves portfolio memberships from Asana. |
| [Get memberships from a project](actions/get-memberships-from-a-project.md) | read | Retrieves project memberships from Asana. |
| [Get memberships from a team](actions/get-memberships-from-a-team.md) | read | Retrieves team memberships from Asana. |
| [Get memberships from a user](actions/get-memberships-from-a-user.md) | read | Retrieves team memberships for a user from Asana. |
| [Get multiple portfolios](actions/get-multiple-portfolios.md) | read | Retrieves portfolios from Asana. |
| [Get multiple project templates](actions/get-multiple-project-templates.md) | read | Retrieves project templates from Asana. |
| [Get multiple tags](actions/get-multiple-tags.md) | read | Retrieves tags from Asana. |
| [Get multiple users](actions/get-multiple-users.md) | read | Retrieves users from Asana. |
| [Get multiple webhooks](actions/get-multiple-webhooks.md) | read | Retrieves webhooks from Asana. |
| [Get objects via typeahead](actions/get-objects-via-typeahead.md) | read | Finds objects in Asana by typeahead. |
| [Get parent goals from a goal](actions/get-parent-goals-from-a-goal.md) | read | Retrieves parent goals for a goal from Asana. |
| [Get portfolio items](actions/get-portfolio-items.md) | read | Retrieves portfolio items from Asana. |
| [Get projects a task is in](actions/get-projects-a-task-is-in.md) | read | Retrieves the projects for a task from Asana. |
| [Get status updates from an object](actions/get-status-updates-from-an-object.md) | read | Retrieves status updates for an object from Asana. |
| [Get statuses from a project](actions/get-statuses-from-a-project.md) | read | Retrieves project statuses from Asana. |
| [Get subtasks from a task](actions/get-subtasks-from-a-task.md) | read | Retrieves subtasks for a task from Asana. |
| [Get tags in a workspace](actions/get-tags-in-a-workspace.md) | read | Retrieves tags in an Asana workspace. |
| [Get task count of a project](actions/get-task-count-of-a-project.md) | read | Retrieves a project's task count from Asana. |
| [Get tasks from a section](actions/get-tasks-from-a-section.md) | read | Retrieves tasks from a section in Asana. |
| [Get tasks from a tag](actions/get-tasks-from-a-tag.md) | read | Retrieves tasks from a tag in Asana. |
| [Get tasks from a user task list](actions/get-tasks-from-a-user-task-list.md) | read | Retrieves tasks from a user task list in Asana. |
| [Get teams for a user](actions/get-teams-for-a-user.md) | read | Retrieves teams for a user from Asana. |
| [Get the workspace memberships for a workspace](actions/get-the-workspace-memberships-for-a-workspace.md) | read | Retrieves workspace memberships for a workspace from Asana. |
| [Get time periods](actions/get-time-periods.md) | read | Retrieves time periods from Asana. |
| [Get users in a team](actions/get-users-in-a-team.md) | read | Retrieves users in an Asana team. |
| [Get users in a workspace or organization](actions/get-users-in-a-workspace-or-organization.md) | read | Retrieves users in an Asana workspace or organization. |
| [Get workspace memberships for a user](actions/get-workspace-memberships-for-a-user.md) | read | Retrieves a user's workspace memberships from Asana. |
| [Instantiate a project from a project template](actions/instantiate-a-project-from-a-project-template.md) | create | Creates a project from an Asana project template. |
| [Move or Insert sections](actions/move-or-insert-sections.md) | create | Moves or inserts sections in an Asana project. |
| [Remove a collaborator from a goal](actions/remove-a-collaborator-from-a-goal.md) | create | Removes a collaborator from a goal in Asana. |
| [Remove a custom field from a portfolio](actions/remove-a-custom-field-from-a-portfolio.md) | create | Removes a custom field from a portfolio in Asana. |
| [Remove a custom field from a project](actions/remove-a-custom-field-from-a-project.md) | create | Removes a custom field from a project in Asana. |
| [Remove a portfolio item](actions/remove-a-portfolio-item.md) | update | Removes an item from an Asana portfolio. |
| [Remove a tag from a task](actions/remove-a-tag-from-a-task.md) | create | Removes a tag from a task in Asana. |
| [Remove followers from a project](actions/remove-followers-from-a-project.md) | create | Removes followers from a project in Asana. |
| [Remove followers from a task](actions/remove-followers-from-a-task.md) | update | Removes followers from a task in Asana. |
| [Remove users from a project](actions/remove-users-from-a-project.md) | update | Removes users from a project in Asana. |
| [Removes a supporting goal relationship](actions/removes-a-supporting-goal-relationship.md) | create | Removes a supporting goal relationship in Asana. |
| [Reorder a custom field's enum](actions/reorder-a-custom-fields-enum.md) | create | Reorders a custom field's enum options in Asana. |
| [Set dependencies for a task](actions/set-dependencies-for-a-task.md) | update | Sets dependencies for a task in Asana. |
| [Set the parent of a task](actions/set-the-parent-of-a-task.md) | create | Sets a task's parent in Asana. |
| [Submit parallel requests](actions/submit-parallel-requests.md) | create | Submits parallel API requests to Asana. |
| [Unlink dependencies from a task](actions/unlink-dependencies-from-a-task.md) | create | Removes dependencies from a task in Asana. |
| [Unlink dependents from a task](actions/unlink-dependents-from-a-task.md) | create | Removes dependents from a task in Asana. |
| [Update a custom field](actions/update-a-custom-field.md) | update | Updates a custom field in Asana. |
| [Update a goal](actions/update-a-goal.md) | update | Updates a goal in Asana. |
| [Update a portfolio](actions/update-a-portfolio.md) | update | Updates a portfolio in Asana. |
| [Update a project brief](actions/update-a-project-brief.md) | update | Updates a project brief in Asana. |
| [Update a section](actions/update-a-section.md) | update | Updates a section in Asana. |
| [Update a story](actions/update-a-story.md) | update | Updates a story in Asana. |
| [Update a tag](actions/update-a-tag.md) | update | Updates a tag in Asana. |
| [Update a team](actions/update-a-team.md) | update | Updates a team in Asana. |
| [Update a webhook](actions/update-a-webhook.md) | update | Updates a webhook in Asana. |
| [Update a workspace](actions/update-a-workspace.md) | update | Updates a workspace in Asana. |
| [Update an enum option](actions/update-an-enum-option.md) | update | Updates an enum option in Asana. |
| [Upload an attachment](actions/upload-an-attachment.md) | create | Uploads an attachment to an object in Asana. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Add followers to a project](actions/add-followers-to-a-project.md) | create | Adds followers to a project in Asana. |
| [Create a project status](actions/create-a-project-status.md) | create | Creates a project status in Asana. |
| [Create a project template from a project](actions/create-a-project-template-from-a-project.md) | create | Creates a project template from a project in Asana. |
| [Delete a project brief](actions/delete-a-project-brief.md) | delete | Deletes a project brief from Asana. |
| [Get a project membership](actions/get-a-project-membership.md) | read | Retrieves a project membership from Asana. |
| [Get multiple projects](actions/get-multiple-projects.md) | read | Retrieves projects from Asana. |
| [Get sections in a project](actions/get-sections-in-a-project.md) | read | Retrieves sections in a project from Asana. |
| [Get tasks from a project](actions/get-tasks-from-a-project.md) | read | Retrieves tasks from a project in Asana. |
| [Update a project](actions/update-a-project.md) | update | Updates a project in Asana. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create a subtask](actions/create-a-subtask.md) | create | Creates a subtask in Asana. |
| [Duplicate a task](actions/duplicate-a-task.md) | create | Duplicates a task in Asana. |
| [Get a section](actions/get-a-section.md) | read | Retrieves a section from Asana. |
| [Get a story](actions/get-a-story.md) | read | Retrieves a story from Asana. |
| [Get multiple tasks](actions/get-multiple-tasks.md) | read | Retrieves tasks from Asana. |
| [Get stories from a task](actions/get-stories-from-a-task.md) | read | Retrieves stories for a task from Asana. |
| [Remove a project from a task](actions/remove-a-project-from-a-task.md) | create | Removes a project from a task in Asana. |
| [Set dependents for a task](actions/set-dependents-for-a-task.md) | create | Sets dependents for a task in Asana. |
| [Update a task](actions/update-a-task.md) | update | Updates a task in Asana. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get a team's projects](actions/get-a-teams-projects.md) | read | Retrieves a team's projects from Asana. |
| [Get team memberships](actions/get-team-memberships.md) | read | Retrieves team memberships from Asana. |
| [Remove a user from a team](actions/remove-a-user-from-a-team.md) | create | Removes a user from a team in Asana. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get multiple workspaces](actions/get-multiple-workspaces.md) | read | Retrieves workspaces from Asana. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get a user](actions/get-a-user.md) | read | Retrieves a user from Asana. |
| [Get a user's task list](actions/get-a-users-task-list.md) | read | Retrieves a user's task list from Asana. |

