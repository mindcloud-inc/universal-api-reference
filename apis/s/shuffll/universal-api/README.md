# <img src="https://images.mindcloud.co/apps/icons/img-0547594574-150x150_1774977949895.png" alt="Shuffll logo" width="28" height="28"> Shuffll: Universal API

API wrapper for Shuffll's AI-powered video creation platform, covering configuration catalogs, organizations, workspaces, branding, assets, templates, projects, enhancement status, and export workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shuffll/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shuffll.com
- **Vendor API docs:** https://api-docs.shuffll.com/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Ai Avatar Option

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Avatar Options](actions/list-ai-avatar-options.md) | read | Retrieves AI avatar options from Shuffll. |

### Ai Voice Option

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Voice Options](actions/list-ai-voice-options.md) | read | Retrieves AI voice options from Shuffll. |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Assets](actions/delete-assets.md) | delete | Deletes existing assets from Shuffll. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from Shuffll. |
| [Move Assets](actions/move-assets.md) | update | Updates asset locations in Shuffll. |
| [Rename Asset](actions/rename-asset.md) | update | Updates an asset name in Shuffll. |

### Asset Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset Folder](actions/create-asset-folder.md) | create | Creates a new asset folder in Shuffll. |

### Branding

| Action | Operation | Description |
| --- | --- | --- |
| [Set Branding Enabled](actions/set-branding-enabled.md) | update | Updates branding settings in Shuffll. |

### Music Track

| Action | Operation | Description |
| --- | --- | --- |
| [List Music Library](actions/list-music-library.md) | read | Retrieves music library items from Shuffll. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Shuffll by ID. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Shuffll. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Shuffll. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Shuffll. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Shuffll by ID. |

### Project Creation Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Creation Status](actions/get-project-creation-status.md) | read | Retrieves project creation status from Shuffll. |

### Project Enhancement Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Enhancement Status](actions/get-project-enhancement-status.md) | read | Retrieves project enhancement status from Shuffll. |

### Project Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Project](actions/export-project.md) | create | Creates a project export in Shuffll. |

### Project Export Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Export Status](actions/get-project-export-status.md) | read | Retrieves project export status from Shuffll. |

### Storytelling Technique

| Action | Operation | Description |
| --- | --- | --- |
| [List Storytelling Techniques](actions/list-storytelling-techniques.md) | read | Retrieves storytelling techniques from Shuffll. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Shuffll. |
| [List Workspace Templates](actions/list-workspace-templates.md) | read | Retrieves workspace templates from Shuffll. |

### Tone Of Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List Tone of Voice Options](actions/list-tone-of-voice-options.md) | read | Retrieves tone of voice options from Shuffll. |

### Video Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Video Tags](actions/list-video-tags.md) | read | Retrieves video tags from Shuffll. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Shuffll by ID. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in Shuffll. |

