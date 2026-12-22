# <img src="https://images.mindcloud.co/apps/icons/openlayer_1775734322833.png" alt="Openlayer logo" width="28" height="28"> Openlayer: Universal API

Openlayer API integration for workspace, project, monitoring, rules, and model-management workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openlayer/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 51
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.openlayer.com
- **Vendor API docs:** https://api.openlayer.com/v1/openapi.json

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (51)

### Build Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Build Info](actions/get-build-info.md) | read | Retrieves build information from the Openlayer API. |

### Builds

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Version](actions/create-project-version.md) | create | Creates a new project version in Openlayer. |
| [Export Version Data](actions/export-version-data.md) | create | Exports version data from the Openlayer API. |
| [Get Project Version Upload URL](actions/get-project-version-upload-url.md) | read | Retrieves a version upload URL for a project in Openlayer. |
| [Get Version](actions/get-version.md) | read | Retrieves version details from the Openlayer API. |
| [List Version Goals](actions/list-version-goals.md) | read | Retrieves goals for a version in Openlayer. |
| [List Version Insights](actions/list-version-insights.md) | read | Retrieves insights for a version in Openlayer. |
| [List Version Results](actions/list-version-results.md) | read | Retrieves results for a version in Openlayer. |

### Evidence

| Action | Operation | Description |
| --- | --- | --- |
| [List Rule Result Evidence](actions/list-rule-result-evidence.md) | read | Retrieves evidence for a rule result in Openlayer. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create Storage Upload URL](actions/create-storage-upload-url.md) | create | Creates a storage upload URL in Openlayer. |
| [Get Storage Download URL](actions/get-storage-download-url.md) | read | Retrieves a storage download URL from Openlayer. |

### Framework

| Action | Operation | Description |
| --- | --- | --- |
| [Get Framework](actions/get-framework.md) | read | Retrieves framework details from the Openlayer API. |
| [List Workspace Frameworks](actions/list-workspace-frameworks.md) | read | Retrieves frameworks for a workspace in Openlayer. |

### Framework Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Framework Document](actions/get-framework-document.md) | read | Retrieves a framework document from Openlayer. |
| [List Framework Documents](actions/list-framework-documents.md) | read | Retrieves documents for a framework in Openlayer. |

### Framework Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Framework Projects](actions/list-framework-projects.md) | read | Retrieves projects for a framework in Openlayer. |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [List Rule Result Goals](actions/list-rule-result-goals.md) | read | Retrieves goals for a rule result in Openlayer. |

### Graph Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inference Pipeline Graph Data](actions/get-inference-pipeline-graph-data.md) | read | Retrieves graph data for an inference pipeline in Openlayer. |

### Health Check

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves health check status from Openlayer. |

### Inference Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inference Pipeline](actions/create-inference-pipeline.md) | create | Creates a new inference pipeline in Openlayer. |
| [Get Inference Pipeline](actions/get-inference-pipeline.md) | read | Retrieves an inference pipeline from Openlayer. |
| [List Inference Pipelines](actions/list-inference-pipelines.md) | read | Retrieves inference pipelines for a project in Openlayer. |

### Inference Pipeline Goal

| Action | Operation | Description |
| --- | --- | --- |
| [List Inference Pipeline Goals](actions/list-inference-pipeline-goals.md) | read | Retrieves goals for an inference pipeline in Openlayer. |

### Inference Pipeline Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Inference Pipeline Results](actions/list-inference-pipeline-results.md) | read | Retrieves results for an inference pipeline in Openlayer. |

### Metric Setting

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Metric Settings](actions/list-project-metric-settings.md) | read | Retrieves metric settings for a project in Openlayer. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves your profile details from Openlayer. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Openlayer. |

### Project Test

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Tests](actions/list-project-tests.md) | read | Retrieves tests for a project in Openlayer. |

### Project Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Versions](actions/list-project-versions.md) | read | Retrieves versions for a project in Openlayer. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Goals](actions/list-project-goals.md) | read | Retrieves goals for a project in Openlayer. |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rule](actions/get-rule.md) | read | Retrieves rule details from the Openlayer API. |
| [List Framework Rules](actions/list-framework-rules.md) | read | Retrieves rules for a framework in Openlayer. |
| [List Framework Section Rules](actions/list-framework-section-rules.md) | read | Retrieves rules for a framework section in Openlayer. |
| [List Framework Subsection Rules](actions/list-framework-subsection-rules.md) | read | Retrieves rules for a framework subsection in Openlayer. |
| [List Workspace Rules](actions/list-workspace-rules.md) | read | Retrieves rules for a workspace in Openlayer. |

### Rule Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rule Result](actions/get-rule-result.md) | read | Retrieves a rule result from Openlayer. |
| [List Rule Results](actions/list-rule-results.md) | read | Retrieves results for a rule in Openlayer. |
| [List Workspace Rule Results](actions/list-workspace-rule-results.md) | read | Retrieves rule results for a workspace in Openlayer. |

### Rule Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Framework Project Rule Stats](actions/get-framework-project-rule-stats.md) | read | Retrieves framework project rule statistics from Openlayer. |
| [Get Workspace Rule Stats](actions/get-workspace-rule-stats.md) | read | Retrieves rule statistics for a workspace in Openlayer. |

### Rule Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Rule Tags](actions/list-workspace-rule-tags.md) | read | Retrieves rule tags for a workspace in Openlayer. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project User Tag](actions/create-project-user-tag.md) | create | Creates a new user tag for a project in Openlayer. |
| [Delete Project User Tag](actions/delete-project-user-tag.md) | delete | Deletes a project user tag from Openlayer. |
| [Update Project User Tag](actions/update-project-user-tag.md) | update | Updates an existing project user tag in Openlayer. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inference Pipeline Session](actions/get-inference-pipeline-session.md) | read | Retrieves a session for an inference pipeline in Openlayer. |
| [Get Inference Pipeline User](actions/get-inference-pipeline-user.md) | read | Retrieves a user for an inference pipeline in Openlayer. |
| [List Inference Pipeline User Sessions](actions/list-inference-pipeline-user-sessions.md) | read |  |

### User Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Project User Tags](actions/list-project-user-tags.md) | read | Retrieves user tags for a project in Openlayer. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves workspace details from the Openlayer API. |

### Workspace Invite

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Invites](actions/list-workspace-invites.md) | read | Retrieves invites for a workspace in Openlayer. |

### Workspace Public Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Public Key](actions/get-workspace-public-key.md) | read | Retrieves a workspace public key from Openlayer. |

