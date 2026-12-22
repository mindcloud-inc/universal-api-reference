# <img src="https://images.mindcloud.co/apps/icons/git-hub_1772812242447.png" alt="GitHub logo" width="28" height="28"> GitHub: Universal API

GitHub is a developer platform for hosting code, reviewing changes, and automating software workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/github/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://github.com
- **Vendor API docs:** https://docs.github.com/en/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/github/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Branches

| Action | Operation | Description |
| --- | --- | --- |
| [List Branches](actions/list-branches.md) | read | Lists branches in a GitHub repository. |

### Check Run

| Action | Operation | Description |
| --- | --- | --- |
| [List Check Runs for Ref](actions/list-check-runs-for-ref.md) | read | Retrieves the check runs for a commit, branch, or tag in GitHub. |

### Commits

| Action | Operation | Description |
| --- | --- | --- |
| [List Commits](actions/list-commits.md) | read | Lists commits in a GitHub repository. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository Content](actions/get-repository-content.md) | read | Retrieves repository content from GitHub. |
| [List Pull Request Files](actions/list-pull-request-files.md) | read | Lists files in a GitHub pull request. |

### Issue Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue Comment](actions/create-issue-comment.md) | create | Creates an issue comment in GitHub. |
| [List Issue Comments](actions/list-issue-comments.md) | read |  |

### Issue Or Pull Request

| Action | Operation | Description |
| --- | --- | --- |
| [Search Issues and Pull Requests](actions/search-issues-and-pull-requests.md) | read | Finds GitHub issues and pull requests by search query. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates an issue in a GitHub repository. |
| [Create Pull Request](actions/create-pull-request.md) | create | Creates a pull request in a GitHub repository. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from a GitHub repository. |
| [Get Pull Request](actions/get-pull-request.md) | read | Retrieves a pull request from a GitHub repository. |
| [List Pull Requests](actions/list-pull-requests.md) | read | Lists pull requests in a GitHub repository. |
| [List Repository Issues](actions/list-repository-issues.md) | read | Lists issues in a GitHub repository. |
| [Merge Pull Request](actions/merge-pull-request.md) | update | Merges a pull request into the base branch in GitHub. |
| [Update Issue](actions/update-issue.md) | update | Updates an issue in a GitHub repository. |
| [Update Pull Request](actions/update-pull-request.md) | update | Updates a pull request in a GitHub repository. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Repository Labels](actions/list-repository-labels.md) | read |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Authenticated User Organizations](actions/list-authenticated-user-organizations.md) | read | Lists GitHub organizations for the authenticated user. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Two Commits](actions/compare-commits.md) | read |  |

### Pull Request

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Pull Request Ready for Review](actions/mark-pull-request-ready-for-review.md) | update |  |
| [Search Pull Request States](actions/search-pull-request-states.md) | read |  |

### Pull Request Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Pull Request Reviews](actions/list-pull-request-reviews.md) | read | Retrieves the reviews submitted on a GitHub pull request. |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [Create Release](actions/create-release.md) | create | Creates a release in a GitHub repository. |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Release](actions/get-latest-release.md) | read | Retrieves the latest published release from a GitHub repository. |
| [List Releases](actions/list-releases.md) | read | Lists releases in a GitHub repository. |

### Repositories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Repository for Authenticated User](actions/create-repository-for-authenticated-user.md) | create | Creates a repository for the authenticated GitHub user. |
| [Get Repository](actions/get-repository.md) | read | Retrieves a repository from GitHub. |
| [List Authenticated User Repositories](actions/list-authenticated-user-repositories.md) | read | Lists GitHub repositories for the authenticated user. |
| [Search Repositories](actions/search-repositories.md) | read | Finds repositories in GitHub by search query. |

### Repository Content

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update File Content](actions/create-or-update-file-content.md) | update | Creates or updates a file in a GitHub repository. |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from a GitHub repository. |

### Review Request

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Requested Reviewers](actions/remove-requested-reviewers.md) | delete |  |
| [Request Pull Request Reviewers](actions/request-pull-request-reviewers.md) | create | Requests reviews from users or teams on a GitHub pull request. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from GitHub. |
| [List Assignees](actions/list-assignees.md) | read | Retrieves the users who can be assigned to issues in a GitHub repository. |

### Workflow Dispatch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow Dispatch Event](actions/create-workflow-dispatch-event.md) | create | Triggers a GitHub Actions workflow run. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Run](actions/get-workflow-run.md) | read | Retrieves a workflow run from GitHub. |
| [List Repository Workflow Runs](actions/list-repository-workflow-runs.md) | read | Lists workflow runs in a GitHub repository. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Repository Workflows](actions/list-repository-workflows.md) | read | Lists workflows in a GitHub repository. |

