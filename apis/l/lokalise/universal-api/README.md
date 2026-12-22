# <img src="https://images.mindcloud.co/apps/icons/images-19_1774637949758.png" alt="Lokalise logo" width="28" height="28"> Lokalise: Universal API

Manage Lokalise translation projects, keys, files, and localization workflows from MindCloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lokalise/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lokalise.com
- **Vendor API docs:** https://developers.lokalise.com/reference/lokalise-rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (32)

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from a Lokalise project. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comments](actions/create-comments.md) | create | Creates comments for a Lokalise key. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes a comment from a Lokalise key. |
| [List Key Comments](actions/list-key-comments.md) | read | Retrieves comments for a Lokalise key. |

### Contributor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contributors](actions/create-contributors.md) | create | Creates contributors in a Lokalise project. |
| [Delete Contributor](actions/delete-contributor.md) | delete | Deletes an existing contributor from Lokalise. |
| [List Contributors](actions/list-contributors.md) | read | Retrieves contributors from a Lokalise project. |
| [Update Contributor](actions/update-contributor.md) | update | Updates an existing contributor in Lokalise. |

### Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create Keys](actions/create-keys.md) | create | Creates keys in a Lokalise project. |
| [Delete Key](actions/delete-key.md) | delete | Deletes an existing key from Lokalise. |
| [List Keys](actions/list-keys.md) | read | Retrieves keys from a Lokalise project. |
| [Retrieve Key](actions/retrieve-key.md) | read | Retrieves a key from a Lokalise project. |
| [Update Key](actions/update-key.md) | update | Updates an existing key in Lokalise. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Languages](actions/list-project-languages.md) | read | Retrieves project languages from Lokalise. |

### Process

| Action | Operation | Description |
| --- | --- | --- |
| [Download Files Async](actions/download-files-async.md) | create | Starts an asynchronous file download in Lokalise. |
| [List Processes](actions/list-processes.md) | read | Retrieves processes from a Lokalise project. |
| [Retrieve Process](actions/retrieve-process.md) | read | Retrieves a process from a Lokalise project. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Lokalise. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Lokalise. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Lokalise. |
| [Retrieve Project](actions/retrieve-project.md) | read | Retrieves a project from Lokalise. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Lokalise. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Screenshots](actions/create-screenshots.md) | create | Creates screenshots in a Lokalise project. |
| [Delete Screenshot](actions/delete-screenshot.md) | delete | Deletes a screenshot from a Lokalise project. |
| [List Screenshots](actions/list-screenshots.md) | read | Retrieves screenshots from a Lokalise project. |
| [Retrieve Screenshot](actions/retrieve-screenshot.md) | read | Retrieves a screenshot from a Lokalise project. |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Snapshot](actions/create-snapshot.md) | create | Creates a snapshot in a Lokalise project. |
| [Delete Snapshot](actions/delete-snapshot.md) | delete | Deletes a snapshot from a Lokalise project. |
| [List Snapshots](actions/list-snapshots.md) | read | Retrieves snapshots from a Lokalise project. |
| [Restore Snapshot](actions/restore-snapshot.md) | create | Restores a snapshot in a Lokalise project. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from a Lokalise project. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [List Translations](actions/list-translations.md) | read | Retrieves translations from a Lokalise project. |

