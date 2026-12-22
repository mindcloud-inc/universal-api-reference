# <img src="https://images.mindcloud.co/apps/icons/crowdin_1774390158875.png" alt="Crowdin logo" width="28" height="28"> Crowdin: Universal API

Crowdin: Localize software, apps, websites, and content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crowdin/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crowdin.com
- **Vendor API docs:** https://support.crowdin.com/developer/api/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Add Branch](actions/add-branch.md) | create | Creates a new branch in a Crowdin project. |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from a Crowdin project. |

### Builds

| Action | Operation | Description |
| --- | --- | --- |
| [Build Project Translation](actions/build-project-translation.md) | create | Starts a project translation build in Crowdin. |
| [Get Project Build Status](actions/get-project-build-status.md) | read | Retrieves project build status from Crowdin. |
| [List Project Builds](actions/list-project-builds.md) | read | Retrieves project builds from Crowdin. |

### Download Link

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Retrieves a download link for a file in Crowdin. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Add File](actions/add-file.md) | create | Creates a new file in a Crowdin project. |
| [Edit File](actions/edit-file.md) | update | Updates an existing file in a Crowdin project. |
| [Get File](actions/get-file.md) | read | Retrieves a file from a Crowdin project. |
| [List Files](actions/list-files.md) | read | Retrieves files from a Crowdin project. |

### File Versions

| Action | Operation | Description |
| --- | --- | --- |
| [List File Revisions](actions/list-file-revisions.md) | read | Retrieves file revisions from a Crowdin project. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Add Storage](actions/add-storage.md) | create | Uploads a file to Crowdin storage. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Add Directory](actions/add-directory.md) | create | Creates a new directory in a Crowdin project. |
| [List Directories](actions/list-directories.md) | read | Retrieves directories from a Crowdin project. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Languages](actions/list-supported-languages.md) | read | Retrieves supported languages from Crowdin. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project](actions/add-project.md) | create | Creates a new project in Crowdin. |
| [Edit Project](actions/edit-project.md) | update | Updates an existing project in Crowdin. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Crowdin. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Crowdin. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Task](actions/add-project-task.md) | create | Creates a new project task in Crowdin. |
| [Get Project Task](actions/get-project-task.md) | read | Retrieves a project task from Crowdin. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves project tasks from Crowdin. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Download Project Translations](actions/download-project-translations.md) | read | Retrieves a download link for project translations in Crowdin. |
| [Get Project Progress](actions/get-project-progress.md) | read | Retrieves project progress by language from Crowdin. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from Crowdin. |

