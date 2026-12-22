# <img src="https://images.mindcloud.co/apps/icons/seqera_1776265471094.png" alt="Seqera logo" width="28" height="28"> Seqera: Universal API

Seqera Platform API for workflow launches, pipeline management, compute environments, datasets, credentials, workspaces, studios, and tokens.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/seqera/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seqera.io
- **Vendor API docs:** https://docs.seqera.io/platform-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Credentials](actions/list-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [List Tokens](actions/list-tokens.md) | read | Retrieves API access tokens from Seqera. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Links](actions/list-data-links.md) | read | Retrieves available data links from Seqera. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Dataset](actions/describe-dataset.md) | read | Retrieves dataset metadata from Seqera. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from a Seqera workspace. |
| [Upload Dataset Version](actions/upload-dataset-version.md) | create | Uploads a new dataset version to Seqera. |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [List Compute Environments](actions/list-compute-environments.md) | read | Retrieves compute environments from Seqera. |
| [Validate Compute Environment Name](actions/validate-compute-environment-name.md) | read | Validates a compute environment name in Seqera. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves available labels from Seqera. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves available organizations from Seqera. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Pipeline Launch](actions/describe-pipeline-launch.md) | read | Retrieves pipeline launch details from Seqera. |
| [Describe Remote Pipeline Repository](actions/describe-pipeline-repository.md) | read | Retrieves remote pipeline repository details from Seqera. |
| [Describe Pipeline Schema](actions/describe-pipeline-schema.md) | read | Retrieves a pipeline schema from Seqera. |
| [List Pipeline Versions](actions/list-pipeline-versions.md) | read | Retrieves pipeline versions from Seqera. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves available pipelines from Seqera. |
| [Validate Pipeline Name](actions/validate-pipeline-name.md) | read | Validates a pipeline name in Seqera. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves available roles from Seqera. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Encrypted Credentials](actions/get-encrypted-credentials.md) | read | Retrieves encrypted credential keys from Seqera. |
| [List Credentials](actions/list-credentials.md) | read | Retrieves available credentials from Seqera. |
| [List SSH Keys](actions/list-ssh-keys.md) | read | Retrieves SSH public keys from Seqera. |
| [Validate Credential Name](actions/validate-credential-name.md) | read | Validates a credential name in Seqera. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Studios](actions/list-studios.md) | read | Retrieves available Studios from Seqera. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Run](actions/cancel-run.md) | update | Cancels a workflow run in Seqera. |
| [Describe Run](actions/describe-run.md) | read | Retrieves workflow run details from Seqera. |
| [List Runs](actions/list-runs.md) | read | Retrieves workflow runs from Seqera. |
| [Retrieve Run Status](actions/retrieve-run-status.md) | read | Retrieves a workflow run status from Seqera. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace Participant](actions/create-workspace-participant.md) | create | Adds a new workspace participant in Seqera. |
| [Describe Workspace](actions/describe-workspace.md) | read | Retrieves workspace details from Seqera. |
| [List Organization Workspaces](actions/list-organization-workspaces.md) | read | Retrieves organization workspaces from Seqera. |
| [List Workspace Participants](actions/list-workspace-participants.md) | read | Retrieves workspace participants from Seqera. |
| [Update Workspace Participant Role](actions/update-workspace-participant-role.md) | update | Updates a workspace participant role in Seqera. |

