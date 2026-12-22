# <img src="https://images.mindcloud.co/apps/icons/git-hub-1772812242447_1777566970607.png" alt="GitHub Utils logo" width="28" height="28"> GitHub Utils: Universal API

GitHub Utils provides utility actions for repositories, issues, pull requests, commits, files, releases, and workflow runs through the GitHub REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gitHubUtils/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://github.com
- **Vendor API docs:** https://docs.github.com/en/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from a GitHub repository. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue Comment](actions/create-issue-comment.md) | create | Creates an issue comment on GitHub. |

### Commit

| Action | Operation | Description |
| --- | --- | --- |
| [List Commits](actions/list-commits.md) | read | Retrieves commits from a GitHub repository. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository Content](actions/get-repository-content.md) | read | Retrieves repository content from GitHub. |
| [List Pull Request Files](actions/list-pull-request-files.md) | read | Retrieves files from a GitHub pull request. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue on GitHub. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from a GitHub repository. |
| [List Repository Issues](actions/list-repository-issues.md) | read | Retrieves issues from a GitHub repository. |
| [Search Issues and Pull Requests](actions/search-issues-and-pull-requests.md) | read | Finds issues and pull requests on GitHub by query. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue on GitHub. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Authenticated User Organizations](actions/list-authenticated-user-organizations.md) | read | Retrieves organizations for the authenticated GitHub user. |

### Pull Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pull Request](actions/create-pull-request.md) | create | Creates a pull request on GitHub. |
| [Get Pull Request](actions/get-pull-request.md) | read | Retrieves a pull request from a GitHub repository. |
| [List Pull Requests](actions/list-pull-requests.md) | read | Retrieves pull requests from a GitHub repository. |
| [Update Pull Request](actions/update-pull-request.md) | update | Updates an existing pull request on GitHub. |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Release](actions/get-latest-release.md) | read | Retrieves the latest release from a GitHub repository. |
| [List Releases](actions/list-releases.md) | read | Retrieves releases from a GitHub repository. |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository](actions/get-repository.md) | read | Retrieves a repository from GitHub. |
| [List Authenticated User Repositories](actions/list-authenticated-user-repositories.md) | read | Retrieves repositories for the authenticated GitHub user. |
| [Search Repositories](actions/search-repositories.md) | read | Finds repositories on GitHub by query. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from GitHub. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [List Repository Workflows](actions/list-repository-workflows.md) | read | Retrieves workflows from a GitHub repository. |

### Workflow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Run](actions/get-workflow-run.md) | read | Retrieves a workflow run from a GitHub repository. |
| [List Repository Workflow Runs](actions/list-repository-workflow-runs.md) | read | Retrieves workflow runs from a GitHub repository. |

