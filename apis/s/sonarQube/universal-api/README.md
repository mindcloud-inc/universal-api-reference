# <img src="https://images.mindcloud.co/apps/icons/sonarqube-icon_1776710480654.png" alt="SonarQube logo" width="28" height="28"> SonarQube: Universal API

SonarQube/SonarCloud code quality and security analysis API integration for projects, issues, measures, quality gates, users, groups, webhooks, and administration workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sonarQube/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 128
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sonarsource.com/products/sonarqube/
- **Vendor API docs:** https://docs.sonarsource.com/sonarqube/latest/extension-guide/web-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Authentication](actions/validate-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/validate-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (128)

### Authentication Session

| Action | Operation | Description |
| --- | --- | --- |
| [Logout](actions/logout.md) | delete | Deletes the current SonarQube authentication session. |

### Authentication Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Authentication](actions/validate-authentication.md) | read | Retrieves SonarQube authentication validation results. |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [List Component Tree](actions/list-component-tree.md) | read | Retrieves a component tree from SonarQube. |
| [Search Components](actions/search-components.md) | read | Finds components in SonarQube. |
| [Show Component](actions/show-component.md) | read | Retrieves a component from SonarQube. |

### Component Measure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Component Measures](actions/get-component-measures.md) | read | Retrieves component measures from SonarQube. |
| [List Component Measures](actions/list-component-measures.md) | read | Retrieves component measures from SonarQube. |

### Compute Engine Activity Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Compute Engine Activity Status](actions/get-compute-engine-activity-status.md) | read | Retrieves compute engine activity status from SonarQube. |

### Compute Engine Component

| Action | Operation | Description |
| --- | --- | --- |
| [Get Compute Engine Component](actions/get-compute-engine-component.md) | read | Retrieves a compute engine component from SonarQube. |

### Compute Engine Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Compute Engine Task](actions/get-compute-engine-task.md) | read | Retrieves a compute engine task from SonarQube. |
| [Search Compute Engine Tasks](actions/search-compute-engine-tasks.md) | read | Finds compute engine tasks in SonarQube. |

### Duplication

| Action | Operation | Description |
| --- | --- | --- |
| [Show Duplications](actions/show-duplications.md) | read | Retrieves duplications from SonarQube. |

### Favorite

| Action | Operation | Description |
| --- | --- | --- |
| [Add Favorite](actions/add-favorite.md) | create | Creates a favorite in SonarQube. |
| [Remove Favorite](actions/remove-favorite.md) | delete | Deletes a favorite from SonarQube. |
| [Search Favorites](actions/search-favorites.md) | read | Finds favorites in SonarQube. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Issue](actions/assign-issue.md) | update | Updates an issue assignee in SonarQube. |
| [Bulk Change Issues](actions/bulk-change-issues.md) | update | Updates multiple issues in SonarQube. |
| [Search Issues](actions/search-issues.md) | read | Finds issues in SonarQube. |
| [Set Issue Tags](actions/set-issue-tags.md) | update | Updates issue tags in SonarQube. |
| [Transition Issue](actions/transition-issue.md) | update | Updates an issue transition in SonarQube. |

### Issue Author

| Action | Operation | Description |
| --- | --- | --- |
| [List Issue Authors](actions/list-issue-authors.md) | read | Retrieves issue authors from SonarQube. |

### Issue Changelog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue Changelog](actions/get-issue-changelog.md) | read | Retrieves an issue changelog from SonarQube. |

### Issue Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Issue Comment](actions/add-issue-comment.md) | create | Creates an issue comment in SonarQube. |
| [Delete Issue Comment](actions/delete-issue-comment.md) | delete | Deletes an issue comment from SonarQube. |
| [Edit Issue Comment](actions/edit-issue-comment.md) | update | Updates an issue comment in SonarQube. |

### Issue Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Issue Tags](actions/list-issue-tags.md) | read | Retrieves issue tags from SonarQube. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves languages from SonarQube. |

### Measure History

| Action | Operation | Description |
| --- | --- | --- |
| [Search Measure History](actions/search-measure-history.md) | read | Finds measure history in SonarQube. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Search Metrics](actions/search-metrics.md) | read | Finds metrics in SonarQube. |

### Metric Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Metric Types](actions/list-metric-types.md) | read | Retrieves metric types from SonarQube. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Add Notification](actions/add-notification.md) | create | Creates a notification in SonarQube. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from SonarQube. |
| [Remove Notification](actions/remove-notification.md) | delete | Deletes a notification from SonarQube. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Permission](actions/add-group-permission.md) | create | Creates a group permission in SonarQube. |
| [Add User Permission](actions/add-user-permission.md) | create | Creates a user permission in SonarQube. |
| [Remove Group Permission](actions/remove-group-permission.md) | delete | Deletes a group permission from SonarQube. |
| [Remove User Permission](actions/remove-user-permission.md) | delete | Deletes a user permission from SonarQube. |

### Permission Template

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group To Permission Template](actions/add-group-to-permission-template.md) | create | Adds a group to a SonarQube permission template. |
| [Add Project Creator To Permission Template](actions/add-project-creator-to-permission-template.md) | create | Adds a project creator to a SonarQube permission template. |
| [Add User To Permission Template](actions/add-user-to-permission-template.md) | create | Adds a user to a SonarQube permission template. |
| [Apply Permission Template](actions/apply-permission-template.md) | update | Updates a SonarQube project with a permission template. |
| [Bulk Apply Permission Template](actions/bulk-apply-permission-template.md) | update | Updates multiple SonarQube projects with a permission template. |
| [Create Permission Template](actions/create-permission-template.md) | create | Creates a permission template in SonarQube. |
| [Delete Permission Template](actions/delete-permission-template.md) | delete | Deletes a permission template from SonarQube. |
| [Remove Group From Permission Template](actions/remove-group-from-permission-template.md) | delete | Removes a group from a SonarQube permission template. |
| [Remove Project Creator From Permission Template](actions/remove-project-creator-from-permission-template.md) | delete | Removes a project creator from a SonarQube permission template. |
| [Remove User From Permission Template](actions/remove-user-from-permission-template.md) | delete | Removes a user from a SonarQube permission template. |
| [Search Permission Templates](actions/search-permission-templates.md) | read | Finds permission templates in SonarQube. |
| [Set Default Permission Template](actions/set-default-permission-template.md) | update | Updates the default permission template in SonarQube. |
| [Update Permission Template](actions/update-permission-template.md) | update | Updates a permission template in SonarQube. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Projects](actions/bulk-delete-projects.md) | delete | Deletes multiple projects from SonarQube. |
| [Create Project](actions/create-project.md) | create | Creates a project in SonarQube. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from SonarQube. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in SonarQube. |
| [Update Project Key](actions/update-project-key.md) | update | Updates a project key in SonarQube. |
| [Update Project Visibility](actions/update-project-visibility.md) | update | Updates project visibility in SonarQube. |

### Project Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project Analysis](actions/delete-project-analysis.md) | delete | Deletes a project analysis from SonarQube. |
| [Search Project Analyses](actions/search-project-analyses.md) | read | Finds project analyses in SonarQube. |
| [Set Project Analysis Baseline](actions/set-project-analysis-baseline.md) | update | Updates a project analysis baseline in SonarQube. |
| [Unset Project Analysis Baseline](actions/unset-project-analysis-baseline.md) | update | Updates a project analysis baseline in SonarQube. |

### Project Analysis Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Analysis Event](actions/create-project-analysis-event.md) | create | Creates a project analysis event in SonarQube. |
| [Delete Project Analysis Event](actions/delete-project-analysis-event.md) | delete | Deletes a project analysis event from SonarQube. |
| [Update Project Analysis Event](actions/update-project-analysis-event.md) | update | Updates a project analysis event in SonarQube. |

### Project Badge

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI Code Assurance Badge](actions/get-ai-code-assurance-badge.md) | read | Retrieves an AI code assurance badge from SonarQube. |
| [Get Project Measure Badge](actions/get-project-measure-badge.md) | read | Retrieves a project measure badge from SonarQube. |
| [Get Project Quality Gate Badge](actions/get-project-quality-gate-badge.md) | read | Retrieves a project quality gate badge from SonarQube. |

### Project Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project Branch](actions/delete-project-branch.md) | delete | Deletes a project branch from SonarQube. |
| [List Project Branches](actions/list-project-branches.md) | read | Retrieves project branches from SonarQube. |
| [Rename Project Branch](actions/rename-project-branch.md) | update | Updates a project branch name in SonarQube. |

### Project Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Link](actions/create-project-link.md) | create | Creates a project link in SonarQube. |
| [Delete Project Link](actions/delete-project-link.md) | delete | Deletes a project link from SonarQube. |
| [Search Project Links](actions/search-project-links.md) | read | Finds project links in SonarQube. |

### Project Pull Request

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project Pull Request](actions/delete-project-pull-request.md) | delete | Deletes a project pull request from SonarQube. |
| [List Project Pull Requests](actions/list-project-pull-requests.md) | read | Retrieves project pull requests from SonarQube. |

### Project Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Search Project Tags](actions/search-project-tags.md) | read | Finds project tags in SonarQube. |
| [Set Project Tags](actions/set-project-tags.md) | update | Updates project tags in SonarQube. |

### Quality Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Change Quality Profile Parent](actions/change-quality-profile-parent.md) | update | Updates a quality profile parent in SonarQube. |
| [Copy Quality Profile](actions/copy-quality-profile.md) | create | Creates a quality profile copy in SonarQube. |
| [Create Quality Profile](actions/create-quality-profile.md) | create | Creates a quality profile in SonarQube. |
| [Delete Quality Profile](actions/delete-quality-profile.md) | delete | Deletes a quality profile from SonarQube. |
| [Rename Quality Profile](actions/rename-quality-profile.md) | update | Updates a quality profile name in SonarQube. |
| [Restore Quality Profile](actions/restore-quality-profile.md) | create | Creates a restored quality profile in SonarQube. |
| [Search Quality Profiles](actions/search-quality-profiles.md) | read | Finds quality profiles in SonarQube. |
| [Set Default Quality Profile](actions/set-default-quality-profile.md) | update | Updates the default quality profile in SonarQube. |

### Quality Profile Backup

| Action | Operation | Description |
| --- | --- | --- |
| [Backup Quality Profile](actions/backup-quality-profile.md) | read | Retrieves a quality profile backup from SonarQube. |

### Quality Profile Changelog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quality Profile Changelog](actions/get-quality-profile-changelog.md) | read | Retrieves a quality profile changelog from SonarQube. |

### Quality Profile Inheritance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quality Profile Inheritance](actions/get-quality-profile-inheritance.md) | read | Retrieves quality profile inheritance from SonarQube. |

### Quality Profile Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project To Quality Profile](actions/add-project-to-quality-profile.md) | create | Adds a project to a SonarQube quality profile. |
| [List Quality Profile Projects](actions/list-quality-profile-projects.md) | read | Retrieves projects for a quality profile in SonarQube. |
| [Remove Project From Quality Profile](actions/remove-project-from-quality-profile.md) | delete | Removes a project from a SonarQube quality profile. |

### Quality Profile Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Quality Profile Rule](actions/activate-quality-profile-rule.md) | update | Updates a quality profile rule in SonarQube. |
| [Activate Quality Profile Rules](actions/activate-quality-profile-rules.md) | update | Updates multiple quality profile rules in SonarQube. |
| [Deactivate Quality Profile Rule](actions/deactivate-quality-profile-rule.md) | update | Updates a quality profile rule in SonarQube. |
| [Deactivate Quality Profile Rules](actions/deactivate-quality-profile-rules.md) | update | Updates multiple quality profile rules in SonarQube. |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Search Rules](actions/search-rules.md) | read | Finds rules in SonarQube. |
| [Show Rule](actions/show-rule.md) | read | Retrieves a rule from SonarQube. |
| [Update Rule](actions/update-rule.md) | update | Updates a rule in SonarQube. |

### Rule Repository

| Action | Operation | Description |
| --- | --- | --- |
| [List Rule Repositories](actions/list-rule-repositories.md) | read | Retrieves rule repositories from SonarQube. |

### Rule Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Rule Tags](actions/list-rule-tags.md) | read | Retrieves rule tags from SonarQube. |

### Security Hotspot

| Action | Operation | Description |
| --- | --- | --- |
| [Change Security Hotspot Status](actions/change-security-hotspot-status.md) | update | Updates a security hotspot status in SonarQube. |
| [Search Security Hotspots](actions/search-security-hotspots.md) | read | Finds security hotspots in SonarQube. |
| [Show Security Hotspot](actions/show-security-hotspot.md) | read | Retrieves a security hotspot from SonarQube. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Setting Values](actions/get-setting-values.md) | read | Retrieves setting values from SonarQube. |
| [Reset Settings](actions/reset-settings.md) | update | Updates settings by resetting values in SonarQube. |
| [Set Setting](actions/set-setting.md) | update | Updates a setting in SonarQube. |

### Setting Definition

| Action | Operation | Description |
| --- | --- | --- |
| [List Setting Definitions](actions/list-setting-definitions.md) | read | Retrieves setting definitions from SonarQube. |

### Source File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Raw Source](actions/get-raw-source.md) | read | Retrieves raw source from SonarQube. |
| [Show Source](actions/show-source.md) | read | Retrieves source code from SonarQube. |

### Source Scm

| Action | Operation | Description |
| --- | --- | --- |
| [Get Source SCM](actions/get-source-scm.md) | read | Retrieves source SCM details from SonarQube. |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Group](actions/add-user-to-group.md) | create | Adds a user to a SonarQube user group. |
| [Create User Group](actions/create-user-group.md) | create | Creates a user group in SonarQube. |
| [Delete User Group](actions/delete-user-group.md) | delete | Deletes a user group from SonarQube. |
| [List User Groups For User](actions/list-user-groups-for-user.md) | read | Retrieves user groups for a SonarQube user. |
| [Remove User From Group](actions/remove-user-from-group.md) | delete | Removes a user from a SonarQube user group. |
| [Search User Groups](actions/search-user-groups.md) | read | Finds user groups in SonarQube. |
| [Update User Group](actions/update-user-group.md) | update | Updates a user group in SonarQube. |

### User Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [List User Group Members](actions/list-user-group-members.md) | read | Retrieves members of a SonarQube user group. |

### User Token

| Action | Operation | Description |
| --- | --- | --- |
| [Generate User Token](actions/generate-user-token.md) | create | Creates a user token in SonarQube. |
| [List User Tokens](actions/list-user-tokens.md) | read | Retrieves user tokens from SonarQube. |
| [Revoke User Token](actions/revoke-user-token.md) | delete | Deletes a user token from SonarQube. |

### Web Api Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [List Web API Endpoints](actions/list-web-api-endpoints.md) | read | Retrieves Web API endpoints from SonarQube. |

### Web Api Response Example

| Action | Operation | Description |
| --- | --- | --- |
| [Get Web API Response Example](actions/get-web-api-response-example.md) | read | Retrieves a Web API response example from SonarQube. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in SonarQube. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from SonarQube. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from SonarQube. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in SonarQube. |

### Webhook Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Delivery](actions/get-webhook-delivery.md) | read | Retrieves a webhook delivery from SonarQube. |
| [List Webhook Deliveries](actions/list-webhook-deliveries.md) | read | Retrieves webhook deliveries from SonarQube. |

