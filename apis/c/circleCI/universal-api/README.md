# <img src="https://images.mindcloud.co/apps/icons/circleci-icon-512_1775750628600.png" alt="CircleCI logo" width="28" height="28"> CircleCI: Universal API

CircleCI lets teams build, test, and deploy software with pipelines, workflows, jobs, contexts, organization controls, and deployment visibility through the CircleCI API v2.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/circleCI/latest
- **Category:** IT Operations / DevOps
- **Actions:** 94
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://circleci.com
- **Vendor API docs:** https://circleci.com/docs/api/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (94)

### Checkout Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout Key](actions/create-checkout-key.md) | create |  |
| [Delete Checkout Key](actions/delete-checkout-key.md) | delete |  |
| [Get Checkout Key](actions/get-checkout-key.md) | read |  |
| [List Checkout Keys](actions/list-checkout-keys.md) | read |  |

### Collaboration

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborations](actions/list-collaborations.md) | read |  |

### Context

| Action | Operation | Description |
| --- | --- | --- |
| [Get Context](actions/get-context.md) | read |  |
| [List Contexts](actions/list-contexts.md) | read |  |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Context](actions/create-context.md) | create |  |
| [Create Context Restriction](actions/create-context-restriction.md) | create |  |
| [Create URL Orb Allow List Entry](actions/create-url-orb-allow-list-entry.md) | create |  |
| [Create Usage Export Job](actions/create-usage-export-job.md) | create |  |
| [Delete Context](actions/delete-context.md) | delete |  |
| [Delete Context Environment Variable](actions/delete-context-environment-variable.md) | delete |  |
| [Delete Context Restriction](actions/delete-context-restriction.md) | delete |  |
| [Delete Organization OIDC Claims](actions/delete-organization-oidc-claims.md) | delete |  |
| [Delete URL Orb Allow List Entry](actions/delete-url-orb-allow-list-entry.md) | delete |  |
| [Get Deploy Component](actions/get-deploy-component.md) | read |  |
| [Get Job Artifacts](actions/get-job-artifacts.md) | read |  |
| [Get Job Tests](actions/get-job-tests.md) | read |  |
| [Get Organization OIDC Claims](actions/get-organization-oidc-claims.md) | read |  |
| [Get Pipeline Config](actions/get-pipeline-config.md) | read |  |
| [Get Schedule](actions/get-schedule.md) | read |  |
| [Get Usage Export Job](actions/get-usage-export-job.md) | read |  |
| [List Context Environment Variables](actions/list-context-environment-variables.md) | read |  |
| [List Context Restrictions](actions/list-context-restrictions.md) | read |  |
| [List Deploy Component Versions](actions/list-deploy-component-versions.md) | read |  |
| [List Deploy Components](actions/list-deploy-components.md) | read |  |
| [List Project Schedules](actions/list-project-schedules.md) | read |  |
| [Patch Organization OIDC Claims](actions/patch-organization-oidc-claims.md) | update |  |
| [Upsert Context Environment Variable](actions/upsert-context-environment-variable.md) | update |  |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deploy Environment](actions/get-deploy-environment.md) | read |  |
| [List Deploy Environments](actions/list-deploy-environments.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Group](actions/create-organization-group.md) | create |  |
| [Delete Organization Group](actions/delete-organization-group.md) | delete |  |
| [Get Organization Group](actions/get-organization-group.md) | read |  |
| [List Organization Groups](actions/list-organization-groups.md) | read |  |

### Insight Branch

| Action | Operation | Description |
| --- | --- | --- |
| [List Insight Branches](actions/list-insight-branches.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Pending Approval Job](actions/approve-pending-approval-job.md) | update |  |
| [Cancel Job By ID](actions/cancel-job-by-id.md) | update |  |
| [Cancel Job By Number](actions/cancel-job-by-number.md) | update |  |
| [List Insight Workflow Jobs](actions/list-insight-workflow-jobs.md) | read |  |

### Job Timeseries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Timeseries](actions/get-job-timeseries.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read |  |
| [Get Project Job Details](actions/get-project-job-details.md) | read |  |
| [List Workflow Jobs](actions/list-workflow-jobs.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Continue Pipeline](actions/continue-pipeline.md) | create |  |
| [List Project Pipelines Mine](actions/list-project-pipelines-mine.md) | read |  |
| [Trigger Pipeline](actions/trigger-pipeline.md) | create |  |
| [Trigger Pipeline Run](actions/trigger-pipeline-run.md) | create |  |

### Pipeline Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline Definition](actions/create-pipeline-definition.md) | create |  |
| [Delete Pipeline Definition](actions/delete-pipeline-definition.md) | delete |  |
| [Get Pipeline Definition](actions/get-pipeline-definition.md) | read |  |
| [List Pipeline Definitions](actions/list-pipeline-definitions.md) | read |  |
| [Update Pipeline Definition](actions/update-pipeline-definition.md) | update |  |

### Pipeline Definition Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Definition Triggers](actions/list-pipeline-definition-triggers.md) | read |  |

### Pipeline Values

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline Values](actions/get-pipeline-values.md) | read |  |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read |  |
| [Get Project Pipeline By Number](actions/get-project-pipeline-by-number.md) | read |  |
| [List Pipelines](actions/list-pipelines.md) | read |  |
| [List Project Pipelines](actions/list-project-pipelines.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [Patch Project Settings](actions/patch-project-settings.md) | update |  |
| [Rollback Project](actions/rollback-project.md) | update |  |

### Project Environment Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Environment Variable](actions/create-project-environment-variable.md) | create |  |
| [Delete Project Environment Variable](actions/delete-project-environment-variable.md) | delete |  |
| [Get Project Environment Variable](actions/get-project-environment-variable.md) | read |  |
| [List Project Environment Variables](actions/list-project-environment-variables.md) | read |  |

### Project Oidc Claims

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project OIDC Claims](actions/delete-project-oidc-claims.md) | delete |  |
| [Get Project OIDC Claims](actions/get-project-oidc-claims.md) | read |  |
| [Patch Project OIDC Claims](actions/patch-project-oidc-claims.md) | update |  |

### Project Workflow Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Workflows Page Data](actions/get-project-workflows-page-data.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project By Slug](actions/get-project-by-slug.md) | read |  |
| [Get Project Settings](actions/get-project-settings.md) | read |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create |  |
| [Delete Schedule](actions/delete-schedule.md) | delete |  |
| [Update Schedule](actions/update-schedule.md) | update |  |

### Url Orb Allow List Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List URL Orb Allow List Entries](actions/list-url-orb-allow-list-entries.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Workflow](actions/cancel-workflow.md) | update |  |
| [Get Insight Workflow](actions/get-insight-workflow.md) | read |  |
| [Get Insight Workflow Summary](actions/get-insight-workflow-summary.md) | read |  |
| [List Insight Workflows](actions/list-insight-workflows.md) | read |  |
| [Rerun Workflow](actions/rerun-workflow.md) | update |  |

### Workflow Test Metric

| Action | Operation | Description |
| --- | --- | --- |
| [List Insight Workflow Test Metrics](actions/list-insight-workflow-test-metrics.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [List Pipeline Workflows](actions/list-pipeline-workflows.md) | read |  |

