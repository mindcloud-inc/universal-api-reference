# <img src="https://images.mindcloud.co/apps/icons/bitbucket-icon-square_1775749976130.png" alt="Bitbucket logo" width="28" height="28"> Bitbucket: Universal API

Bitbucket Cloud is Atlassian's Git repository hosting and collaboration platform for repositories, pull requests, pipelines, projects, snippets, and workspace administration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bitbucket/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 52
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bitbucket.org/
- **Vendor API docs:** https://developer.atlassian.com/cloud/bitbucket/rest/api-group-workspaces/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workspace](actions/get-workspace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitbucket/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspace": "mindcloudbitbucket20260409"
  }
}'
```

## Actions (52)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Pull Request Activity](actions/list-pull-request-activity.md) | read | Retrieves pull request activity from Bitbucket. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download Artifact Link](actions/get-download-artifact-link.md) | read | Retrieves a download artifact link from Bitbucket. |
| [List Repository Downloads](actions/list-repository-downloads.md) | read | Retrieves repository download artifacts from Bitbucket. |

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Branch](actions/get-branch.md) | read | Retrieves a branch from Bitbucket. |
| [List Branches](actions/list-branches.md) | read | Retrieves open branches from Bitbucket. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Commit Comment](actions/get-commit-comment.md) | read | Retrieves a commit comment from Bitbucket. |
| [Get Pull Request Comment](actions/get-pull-request-comment.md) | read | Retrieves a pull request comment from Bitbucket. |
| [List Commit Comments](actions/list-commit-comments.md) | read | Retrieves commit comments from Bitbucket. |
| [List Pull Request Comments](actions/list-pull-request-comments.md) | read | Retrieves pull request comments from Bitbucket. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Snippet Comment](actions/get-snippet-comment.md) | read | Retrieves a snippet comment from Bitbucket. |
| [List Snippet Comments](actions/list-snippet-comments.md) | read | Retrieves snippet comments from Bitbucket. |

### Commit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Commit](actions/get-commit.md) | read | Retrieves a commit from Bitbucket. |
| [List Commits](actions/list-commits.md) | read | Retrieves commits from Bitbucket. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Snippet](actions/get-snippet.md) | read | Retrieves a snippet from Bitbucket. |
| [List Snippets in Workspace](actions/list-snippets-in-workspace.md) | read | Retrieves snippets from a Bitbucket workspace. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a pipeline from Bitbucket. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Bitbucket. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Bitbucket. |
| [List Projects in Workspace](actions/list-projects-in-workspace.md) | read | Retrieves projects from a Bitbucket workspace. |

### Pull Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pull Request](actions/get-pull-request.md) | read | Retrieves a pull request from Bitbucket. |
| [List Pull Requests](actions/list-pull-requests.md) | read | Retrieves pull requests from Bitbucket. |

### Repositories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Repository](actions/create-or-update-repository.md) | create | Creates or updates a repository in Bitbucket. |
| [Delete Repository](actions/delete-repository.md) | delete | Deletes a repository from Bitbucket. |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository](actions/get-repository.md) | read | Retrieves a repository from Bitbucket. |
| [List Repositories in Workspace](actions/list-repositories-in-workspace.md) | read | Retrieves repositories from a Bitbucket workspace. |
| [List Repository Forks](actions/list-repository-forks.md) | read | Retrieves repository forks from Bitbucket. |

### Repository Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Repository Permissions](actions/list-workspace-repository-permissions.md) | read | Retrieves workspace repository permissions from Bitbucket. |

### Repository Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository Settings Inheritance](actions/get-repository-settings-inheritance.md) | read | Retrieves repository settings inheritance from Bitbucket. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Pull Request Statuses](actions/list-pull-request-statuses.md) | read | Retrieves pull request commit statuses from Bitbucket. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Bitbucket. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Bitbucket. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pull Request Task](actions/get-pull-request-task.md) | read | Retrieves a pull request task from Bitbucket. |
| [List Pull Request Tasks](actions/list-pull-request-tasks.md) | read | Retrieves pull request tasks from Bitbucket. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Check Snippet Watching](actions/check-snippet-watching.md) | read | Retrieves current snippet watch status from Bitbucket. |
| [Get Branch Restriction Rule](actions/get-branch-restriction-rule.md) | read | Retrieves a branch restriction rule from Bitbucket. |
| [Get Effective Branching Model](actions/get-effective-branching-model.md) | read | Retrieves the effective branching model from Bitbucket. |
| [Get Repository Branching Model](actions/get-repository-branching-model.md) | read | Retrieves a repository branching model from Bitbucket. |
| [Get Repository Branching Model Settings](actions/get-repository-branching-model-settings.md) | read | Retrieves repository branching model settings from Bitbucket. |
| [Get Repository Deploy Key](actions/get-repository-deploy-key.md) | read | Retrieves a repository deploy key from Bitbucket. |
| [List Branch Restrictions](actions/list-branch-restrictions.md) | read | Retrieves branch restrictions from Bitbucket. |
| [List Repository Deploy Keys](actions/list-repository-deploy-keys.md) | read | Retrieves repository deploy keys from Bitbucket. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Member](actions/get-workspace-member.md) | read | Retrieves a workspace member from Bitbucket. |
| [List Project Default Reviewers](actions/list-project-default-reviewers.md) | read | Retrieves project default reviewers from Bitbucket. |
| [List Repository Watchers](actions/list-repository-watchers.md) | read | Retrieves repository watchers from Bitbucket. |
| [List Workspace Members](actions/list-workspace-members.md) | read | Retrieves workspace members from Bitbucket. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Snippet Watchers](actions/list-snippet-watchers.md) | read | Retrieves snippet watchers from Bitbucket. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository Webhook](actions/get-repository-webhook.md) | read | Retrieves a repository webhook from Bitbucket. |
| [List Repository Webhooks](actions/list-repository-webhooks.md) | read | Retrieves repository webhooks from Bitbucket. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Bitbucket. |
| [List My Workspaces](actions/list-my-workspaces.md) | read | Retrieves your Bitbucket workspaces. |

### Workspace Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Workspace Permission](actions/get-user-workspace-permission.md) | read | Retrieves your workspace permission from Bitbucket. |
| [List Workspace Permissions](actions/list-workspace-permissions.md) | read | Retrieves workspace permissions from Bitbucket. |

