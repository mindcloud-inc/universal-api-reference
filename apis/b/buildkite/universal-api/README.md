# <img src="https://images.mindcloud.co/apps/icons/buildkite-icon-square_1775573763254.png" alt="Buildkite logo" width="28" height="28"> Buildkite: Universal API

Buildkite is a CI/CD platform for running pipelines, builds, jobs, artifacts, teams, and organization-level automation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/buildkite/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://buildkite.com
- **Vendor API docs:** https://buildkite.com/docs/apis/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Access Token](actions/get-current-access-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/get-current-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Access Token](actions/get-current-access-token.md) | read | Retrieves the current access token from Buildkite. |
| [Revoke Current Access Token](actions/revoke-current-access-token.md) | delete | Revokes the current access token in Buildkite. |

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation](actions/create-annotation.md) | create | Creates a build annotation in Buildkite. |
| [Delete Annotation](actions/delete-annotation.md) | delete | Deletes a build annotation from Buildkite. |
| [List Build Annotations](actions/list-build-annotations.md) | read | Retrieves build annotations from Buildkite. |

### Artifact

| Action | Operation | Description |
| --- | --- | --- |
| [Download Artifact](actions/download-artifact.md) | read | Downloads an artifact from Buildkite. |
| [List Build Artifacts](actions/list-build-artifacts.md) | read | Retrieves build artifacts from Buildkite. |
| [List Job Artifacts](actions/list-job-artifacts.md) | read | Retrieves job artifacts from Buildkite. |

### Build

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Build](actions/cancel-build.md) | update | Cancels an existing build in Buildkite. |
| [Create Build](actions/create-build.md) | create | Creates a new build in Buildkite. |
| [Get Build](actions/get-build.md) | read | Retrieves a build from Buildkite. |
| [List All Builds](actions/list-all-builds.md) | read | Retrieves all builds from Buildkite. |
| [List Organization Builds](actions/list-organization-builds.md) | read | Retrieves organization builds from Buildkite. |
| [List Pipeline Builds](actions/list-pipeline-builds.md) | read | Retrieves pipeline builds from Buildkite. |
| [Rebuild Build](actions/rebuild-build.md) | update | Rebuilds an existing build in Buildkite. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Job Log](actions/delete-job-log.md) | delete | Deletes a job log from Buildkite. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Buildkite. |
| [Get Job Log](actions/get-job-log.md) | read | Retrieves a job log from Buildkite. |
| [Reprioritize Job](actions/reprioritize-job.md) | update | Reprioritizes an existing job in Buildkite. |
| [Retry Job](actions/retry-job.md) | update | Retries an existing job in Buildkite. |
| [Unblock Job](actions/unblock-job.md) | update | Unblocks an existing job in Buildkite. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Member](actions/get-organization-member.md) | read | Retrieves an organization member from Buildkite. |
| [Get Team Member](actions/get-team-member.md) | read | Retrieves a team member from Buildkite. |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves organization members from Buildkite. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Buildkite. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Buildkite. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Buildkite. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a pipeline from Buildkite. |
| [Get Team Pipeline](actions/get-team-pipeline.md) | read | Retrieves a team pipeline from Buildkite. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Buildkite. |
| [List Team Pipelines](actions/list-team-pipelines.md) | read | Retrieves team pipelines from Buildkite. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Buildkite. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Buildkite. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Buildkite. |

