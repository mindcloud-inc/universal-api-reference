# <img src="https://images.mindcloud.co/apps/icons/growthbook-icon_1776455736610.png" alt="GrowthBook logo" width="28" height="28"> GrowthBook: Universal API

GrowthBook is an open-source feature flagging and experimentation platform with a REST API for managing projects, features, experiments, metrics, environments, SDK connections, and related configuration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/growthBook/latest
- **Category:** IT Operations / DevOps
- **Actions:** 179
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.growthbook.io
- **Vendor API docs:** https://docs.growthbook.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (179)

### Analyticsexploration

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Data Source based visualization](actions/post-data-source-exploration.md) | create | Creates a data source visualization in GrowthBook. |
| [Run a Fact Table based visualization](actions/post-fact-table-exploration.md) | create | Runs a fact table visualization in GrowthBook. |
| [Create a Metric based visualization](actions/post-metric-exploration.md) | create | Creates a metric-based visualization in GrowthBook. |

### Archetype

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single archetype](actions/delete-archetype.md) | delete | Deletes an existing archetype from GrowthBook. |
| [Get a single archetype](actions/get-archetype.md) | read | Retrieves an archetype from your GrowthBook organization. |
| [Get the organization's archetypes](actions/list-archetypes.md) | read | Retrieves the organization's archetypes from GrowthBook. |
| [Create a single archetype](actions/post-archetype.md) | create | Creates a new archetype in GrowthBook. |
| [Update a single archetype](actions/put-archetype.md) | update | Updates an existing archetype in GrowthBook. |

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single attribute](actions/delete-attribute.md) | delete | Deletes an existing attribute from GrowthBook. |
| [Get the organization's attributes](actions/list-attributes.md) | read | Retrieves the organization's attributes from GrowthBook. |
| [Create a new attribute](actions/post-attribute.md) | create | Creates a new attribute in GrowthBook. |
| [Update an attribute](actions/put-attribute.md) | update | Updates an existing attribute in GrowthBook. |

### Code Reference

| Action | Operation | Description |
| --- | --- | --- |
| [Get list of code references for a single feature id](actions/get-code-refs.md) | read | Retrieves code references for a GrowthBook feature. |
| [Get list of all code references for the current organization](actions/list-code-refs.md) | read | Retrieves code references from your GrowthBook organization. |
| [Submit list of code references](actions/post-code-refs.md) | create | Submits code references to your GrowthBook organization. |

### Customfield

| Action | Operation | Description |
| --- | --- | --- |
| [Create a single customField](actions/create-custom-field.md) | create | Creates a new custom field in GrowthBook. |
| [Delete a single customField](actions/delete-custom-field.md) | delete | Deletes an existing custom field from GrowthBook. |
| [Get a single customField](actions/get-custom-field.md) | read | Retrieves a custom field from your GrowthBook organization. |
| [Get all custom fields](actions/list-custom-fields.md) | read | Retrieves custom fields from your GrowthBook organization. |
| [Update a single customField](actions/update-custom-field.md) | update | Updates an existing custom field in GrowthBook. |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Create a single dashboard](actions/create-dashboard.md) | create | Creates a new dashboard in GrowthBook. |
| [Delete a single dashboard](actions/delete-dashboard.md) | delete | Deletes an existing dashboard from GrowthBook. |
| [Get a single dashboard](actions/get-dashboard.md) | read | Retrieves a dashboard from your GrowthBook organization. |
| [Get all dashboards for an experiment](actions/get-dashboards-for-experiment.md) | read | Retrieves dashboards for a GrowthBook experiment. |
| [Get all dashboards](actions/list-dashboards.md) | read | Retrieves dashboards from your GrowthBook organization. |
| [Update a single dashboard](actions/update-dashboard.md) | update | Updates an existing dashboard in GrowthBook. |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get a single data source](actions/get-data-source.md) | read | Retrieves a data source from your GrowthBook organization. |
| [Get a Data Source's Information Schema](actions/get-information-schema.md) | read | Retrieves a data source information schema from GrowthBook. |
| [Get a single Information Schema Table by id](actions/get-information-schema-table.md) | read | Retrieves an information schema table from GrowthBook. |
| [Get all data sources](actions/list-data-sources.md) | read | Retrieves data sources from your GrowthBook organization. |

### Dimension

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single dimension](actions/delete-dimension.md) | delete | Deletes an existing dimension from GrowthBook. |
| [Get a single dimension](actions/get-dimension.md) | read | Retrieves a dimension from your GrowthBook organization. |
| [Get all dimensions](actions/list-dimensions.md) | read | Retrieves dimensions from your GrowthBook organization. |
| [Create a single dimension](actions/post-dimension.md) | create | Creates a new dimension in GrowthBook. |
| [Update a single dimension](actions/update-dimension.md) | update | Updates an existing dimension in GrowthBook. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single environment](actions/delete-environment.md) | delete | Deletes an existing environment from GrowthBook. |
| [Get the organization's environments](actions/list-environments.md) | read | Retrieves the organization's environments from GrowthBook. |
| [Create a new environment](actions/post-environment.md) | create | Creates a new environment in GrowthBook. |
| [Update an environment](actions/put-environment.md) | update | Updates an existing environment in GrowthBook. |

### Experiment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a variation screenshot](actions/delete-variation-screenshot.md) | delete | Deletes a variation screenshot from GrowthBook. |
| [Get a single experiment](actions/get-experiment.md) | read | Retrieves an experiment from your GrowthBook organization. |
| [Get a list of experiments with names and ids](actions/get-experiment-names.md) | read | Retrieves experiment names and IDs from GrowthBook. |
| [Get results for an experiment](actions/get-experiment-results.md) | read | Retrieves results for a GrowthBook experiment. |
| [Get all experiments](actions/list-experiments.md) | read | Retrieves experiments from your GrowthBook organization. |
| [Create a single experiment](actions/post-experiment.md) | create | Creates a new experiment in GrowthBook. |
| [Create Experiment Snapshot](actions/post-experiment-snapshot.md) | create | Creates an experiment snapshot in GrowthBook. |
| [Upload a variation screenshot](actions/post-variation-image-upload.md) | create | Uploads a variation screenshot to GrowthBook. |
| [Update a single experiment](actions/update-experiment.md) | update | Updates an existing experiment in GrowthBook. |

### Experimenttemplate

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk create or update experiment templates](actions/bulk-import-experiment-templates.md) | create | Bulk creates or updates experiment templates in GrowthBook. |
| [Create a single experimentTemplate](actions/create-experiment-template.md) | create | Creates a new experiment template in GrowthBook. |
| [Delete a single experimentTemplate](actions/delete-experiment-template.md) | delete | Deletes an existing experiment template from GrowthBook. |
| [Get a single experimentTemplate](actions/get-experiment-template.md) | read | Retrieves an experiment template from your GrowthBook organization. |
| [Get all experimentTemplates](actions/list-experiment-templates.md) | read | Retrieves experimenttemplates from your GrowthBook organization. |
| [Update a single experimentTemplate](actions/update-experiment-template.md) | update | Updates an existing experiment template in GrowthBook. |

### Fact Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single fact metric](actions/delete-fact-metric.md) | delete | Deletes an existing fact metric from GrowthBook. |
| [Get a single fact metric](actions/get-fact-metric.md) | read | Retrieves a fact metric from your GrowthBook organization. |
| [Get all fact metrics](actions/list-fact-metrics.md) | read | Retrieves fact metrics from your GrowthBook organization. |
| [Create a single fact metric](actions/post-fact-metric.md) | create | Creates a new fact metric in GrowthBook. |
| [Create a fact metric analysis](actions/post-fact-metric-analysis.md) | create | Creates a fact metric analysis in GrowthBook. |
| [Update a single fact metric](actions/update-fact-metric.md) | create | Updates an existing fact metric in GrowthBook. |

### Fact Table

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single fact table](actions/delete-fact-table.md) | delete | Deletes an existing fact table from GrowthBook. |
| [Deletes a single fact table filter](actions/delete-fact-table-filter.md) | delete | Deletes a fact table filter from GrowthBook. |
| [Get a single fact table](actions/get-fact-table.md) | read | Retrieves a fact table from your GrowthBook organization. |
| [Get a single fact filter](actions/get-fact-table-filter.md) | read | Retrieves a fact table filter from GrowthBook. |
| [Get all filters for a fact table](actions/list-fact-table-filters.md) | read | Retrieves filters for a GrowthBook fact table. |
| [Get all fact tables](actions/list-fact-tables.md) | read | Retrieves fact tables from your GrowthBook organization. |
| [Bulk import fact tables, filters, and metrics](actions/post-bulk-import-facts.md) | create | Bulk imports fact tables, filters, and metrics into GrowthBook. |
| [Create a single fact table](actions/post-fact-table.md) | create | Creates a new fact table in GrowthBook. |
| [Create a single fact table filter](actions/post-fact-table-filter.md) | create | Creates a fact table filter in GrowthBook. |
| [Update a single fact table](actions/update-fact-table.md) | update | Updates an existing fact table in GrowthBook. |
| [Update a single fact table filter](actions/update-fact-table-filter.md) | create | Updates a fact table filter in GrowthBook. |

### Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single feature](actions/delete-feature.md) | delete | Deletes an existing feature from GrowthBook. |
| [Get a single feature](actions/get-feature.md) | read | Retrieves a feature from your GrowthBook organization. |
| [Get list of feature keys](actions/get-feature-keys.md) | read | Retrieves feature keys from your GrowthBook organization. |
| [Get stale status for one or more features](actions/get-feature-stale.md) | read | Retrieves stale status for GrowthBook features. |
| [Get all features](actions/list-features.md) | read | Retrieves features from your GrowthBook organization. |
| [Create a single feature](actions/post-feature.md) | create | Creates a new feature in GrowthBook. |
| [Revert a feature to a specific revision](actions/revert-feature.md) | update | Reverts a feature to a specific GrowthBook revision. |
| [Toggle a feature in one or more environments](actions/toggle-feature.md) | update | Toggles a feature in GrowthBook environments. |
| [Partially update a feature](actions/update-feature.md) | update | Updates an existing feature in GrowthBook. |

### Feature Revision

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a rule from a draft revision](actions/delete-feature-revision-rule.md) | delete | Deletes a rule from a GrowthBook feature revision. |
| [Remove ramp schedule from a rule](actions/delete-feature-revision-rule-ramp-schedule.md) | delete | Removes a ramp schedule from a GrowthBook rule. |
| [Get a single feature revision](actions/get-feature-revision.md) | read | Retrieves a feature revision from your GrowthBook organization. |
| [Get the most recent active draft revision](actions/get-feature-revision-latest.md) | read | Retrieves the latest draft feature revision from GrowthBook. |
| [Get merge status for a draft revision](actions/get-feature-revision-merge-status.md) | read | Retrieves merge status for a GrowthBook draft revision. |
| [List revisions for a feature](actions/get-feature-revisions.md) | read | Retrieves revisions for a GrowthBook feature. |
| [List feature revisions](actions/list-revisions.md) | read | Retrieves feature revisions from your GrowthBook organization. |
| [Create a draft revision](actions/post-feature-revision.md) | create | Creates a draft feature revision in GrowthBook. |
| [Discard a draft revision](actions/post-feature-revision-discard.md) | update | Discards a draft feature revision in GrowthBook. |
| [Publish a draft revision](actions/post-feature-revision-publish.md) | update | Publishes a draft feature revision in GrowthBook. |
| [Rebase a draft revision onto the current live version](actions/post-feature-revision-rebase.md) | update | Rebases a draft feature revision in GrowthBook. |
| [Request review for a draft revision](actions/post-feature-revision-request-review.md) | create | Requests review for a GrowthBook draft revision. |
| [Revert the feature to a prior revision](actions/post-feature-revision-revert.md) | update | Reverts a GrowthBook feature to a prior revision. |
| [Add a rule to a draft revision](actions/post-feature-revision-rule-add.md) | create | Adds a rule to a GrowthBook feature revision. |
| [Reorder rules in an environment](actions/post-feature-revision-rules-reorder.md) | update | Reorders rules in a GrowthBook feature revision. |
| [Submit a review on a draft revision](actions/post-feature-revision-submit-review.md) | create | Submits a review for a GrowthBook draft revision. |
| [Toggle an environment on/off in a draft revision](actions/post-feature-revision-toggle.md) | update | Toggles an environment in a GrowthBook feature revision. |
| [Set archived state in a draft revision](actions/put-feature-revision-archive.md) | update | Sets archived state for a GrowthBook feature revision. |
| [Set the default value in a draft revision](actions/put-feature-revision-default-value.md) | update | Sets the default value for a GrowthBook feature revision. |
| [Set holdout in a draft revision](actions/put-feature-revision-holdout.md) | update | Sets holdout for a GrowthBook feature revision. |
| [Update revision metadata (comment, title, feature metadata)](actions/put-feature-revision-metadata.md) | update | Updates metadata for a GrowthBook feature revision. |
| [Set feature-level prerequisites in a draft revision](actions/put-feature-revision-prerequisites.md) | update | Sets prerequisites for a GrowthBook feature revision. |
| [Update a rule in a draft revision](actions/put-feature-revision-rule.md) | update | Updates a rule in a GrowthBook feature revision. |
| [Set ramp schedule for a rule](actions/put-feature-revision-rule-ramp-schedule.md) | update | Sets a ramp schedule for a GrowthBook rule. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Removes a single user from an organization](actions/delete-member.md) | delete | Removes a member from your GrowthBook organization. |
| [Get all organization members](actions/list-members.md) | read | Retrieves organization members from your GrowthBook organization. |
| [Update a member's global role (including any enviroment restrictions, if applicable). Can also update a member's project roles if your plan supports it.](actions/update-member-role.md) | update | Updates a member role in GrowthBook. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a metric](actions/delete-metric.md) | delete | Deletes an existing metric from GrowthBook. |
| [Get a single metric](actions/get-metric.md) | read | Retrieves a metric from your GrowthBook organization. |
| [Get all metrics](actions/list-metrics.md) | read | Retrieves metrics from your GrowthBook organization. |
| [Create a single metric](actions/post-metric.md) | create | Creates a new metric in GrowthBook. |
| [Update a metric](actions/put-metric.md) | update | Updates an existing metric in GrowthBook. |

### Metricgroup

| Action | Operation | Description |
| --- | --- | --- |
| [Create a single metricGroup](actions/create-metric-group.md) | create | Creates a new metric group in GrowthBook. |
| [Delete a single metricGroup](actions/delete-metric-group.md) | delete | Deletes an existing metric group from GrowthBook. |
| [Get a single metricGroup](actions/get-metric-group.md) | read | Retrieves a metric group from your GrowthBook organization. |
| [Get all metricGroups](actions/list-metric-groups.md) | read | Retrieves metricgroups from your GrowthBook organization. |
| [Update a single metricGroup](actions/update-metric-group.md) | update | Updates an existing metric group in GrowthBook. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get all organizations (only for super admins on multi-org Enterprise Plan only)](actions/list-organizations.md) | read | Retrieves organizations from your GrowthBook account. |
| [Create a single organization (only for super admins on multi-org Enterprise Plan only)](actions/post-organization.md) | create | Creates a new organization in GrowthBook. |
| [Edit a single organization (only for super admins on multi-org Enterprise Plan only)](actions/put-organization.md) | update | Updates an existing organization in GrowthBook. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single project](actions/delete-project.md) | delete | Deletes an existing project from GrowthBook. |
| [Get a single project](actions/get-project.md) | read | Retrieves a project from your GrowthBook organization. |
| [Get all projects](actions/list-projects.md) | read | Retrieves projects from your GrowthBook organization. |
| [Create a single project](actions/post-project.md) | create | Creates a new project in GrowthBook. |
| [Edit a single project](actions/put-project.md) | update | Updates an existing project in GrowthBook. |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Get a single query](actions/get-query.md) | read | Retrieves a query from your GrowthBook organization. |

### Ramp Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Add a target rule to a ramp schedule](actions/add-target-ramp-schedule.md) | create | Adds a target rule to a GrowthBook ramp schedule. |
| [Approve the current pending-approval step](actions/approve-step-ramp-schedule.md) | create | Approves the current step in a GrowthBook ramp schedule. |
| [Complete a ramp schedule immediately](actions/complete-ramp-schedule.md) | create | Completes a GrowthBook ramp schedule immediately. |
| [Create a single rampSchedule](actions/create-ramp-schedule.md) | create | Creates a new ramp schedule in GrowthBook. |
| [Delete a single rampSchedule](actions/delete-ramp-schedule.md) | delete | Deletes an existing ramp schedule from GrowthBook. |
| [Remove a target rule from a ramp schedule](actions/eject-target-ramp-schedule.md) | create | Removes a target rule from a GrowthBook ramp schedule. |
| [Get a single rampSchedule](actions/get-ramp-schedule.md) | read | Retrieves a ramp schedule from your GrowthBook organization. |
| [Jump to a specific step](actions/jump-ramp-schedule.md) | create | Jumps to a specific step in a GrowthBook ramp schedule. |
| [Get all rampSchedules](actions/list-ramp-schedules.md) | read | Retrieves ramp schedules from your GrowthBook organization. |
| [Pause a ramp schedule](actions/pause-ramp-schedule.md) | create | Pauses a ramp schedule in GrowthBook. |
| [Resume a paused ramp schedule](actions/resume-ramp-schedule.md) | create | Resumes a ramp schedule in GrowthBook. |
| [Roll back a ramp schedule](actions/rollback-ramp-schedule.md) | create | Rolls back a ramp schedule in GrowthBook. |
| [Start a ramp schedule](actions/start-ramp-schedule.md) | create | Starts a ramp schedule in GrowthBook. |
| [Update a single rampSchedule](actions/update-ramp-schedule.md) | update | Updates an existing ramp schedule in GrowthBook. |

### Rampscheduletemplate

| Action | Operation | Description |
| --- | --- | --- |
| [Create a single rampScheduleTemplate](actions/create-ramp-schedule-template.md) | create | Creates a new ramp schedule template in GrowthBook. |
| [Delete a single rampScheduleTemplate](actions/delete-ramp-schedule-template.md) | delete | Deletes an existing ramp schedule template from GrowthBook. |
| [Get a single rampScheduleTemplate](actions/get-ramp-schedule-template.md) | read | Retrieves a ramp schedule template from your GrowthBook organization. |
| [Get all rampScheduleTemplates](actions/list-ramp-schedule-templates.md) | read | Retrieves rampscheduletemplates from your GrowthBook organization. |
| [Update a single rampScheduleTemplate](actions/update-ramp-schedule-template.md) | update | Updates an existing ramp schedule template in GrowthBook. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get a SDK payload](actions/get-sdk-payload.md) | read | Retrieves an SDK payload from GrowthBook. |
| [Postcopytransform](actions/post-copy-transform.md) | create | Copies a transform in your GrowthBook organization. |

### Saved Group

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single saved group](actions/delete-saved-group.md) | delete | Deletes an existing saved group from GrowthBook. |
| [Get a single saved group](actions/get-saved-group.md) | read | Retrieves a saved group from your GrowthBook organization. |
| [Get all saved group](actions/list-saved-groups.md) | read | Retrieves saved groups from your GrowthBook organization. |
| [Create a single saved group](actions/post-saved-group.md) | create | Creates a new saved group in GrowthBook. |
| [Partially update a single saved group](actions/update-saved-group.md) | update | Updates an existing saved group in GrowthBook. |

### Sdk Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single SDK connection](actions/delete-sdk-connection.md) | delete | Deletes an existing SDK connection from GrowthBook. |
| [Get a single sdk connection](actions/get-sdk-connection.md) | read | Retrieves a SDK connection from your GrowthBook organization. |
| [Get all sdk connections](actions/list-sdk-connections.md) | read | Retrieves SDK connections from your GrowthBook organization. |
| [Find a single sdk connection by its key](actions/lookup-sdk-connection-by-key.md) | read | Retrieves an SDK connection by key from GrowthBook. |
| [Create a single sdk connection](actions/post-sdk-connection.md) | create | Creates a new SDK connection in GrowthBook. |
| [Update a single sdk connection](actions/put-sdk-connection.md) | update | Updates an existing SDK connection in GrowthBook. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes a single segment](actions/delete-segment.md) | delete | Deletes an existing segment from GrowthBook. |
| [Get a single segment](actions/get-segment.md) | read | Retrieves a segment from your GrowthBook organization. |
| [Get all segments](actions/list-segments.md) | read | Retrieves segments from your GrowthBook organization. |
| [Create a single segment](actions/post-segment.md) | create | Creates a new segment in GrowthBook. |
| [Update a single segment](actions/update-segment.md) | update | Updates an existing segment in GrowthBook. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get organization settings](actions/get-settings.md) | read | Retrieves organization settings from your GrowthBook account. |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Get an experiment snapshot status](actions/get-experiment-snapshot.md) | read | Retrieves experiment snapshot status from GrowthBook. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Add members to team](actions/add-team-members.md) | create | Adds members to a team in GrowthBook. |
| [Create a single team](actions/create-team.md) | create | Creates a new team in GrowthBook. |
| [Delete a single team](actions/delete-team.md) | delete | Deletes an existing team from GrowthBook. |
| [Get a single team](actions/get-team.md) | read | Retrieves a team from your GrowthBook organization. |
| [Get all teams](actions/list-teams.md) | read | Retrieves teams from your GrowthBook organization. |
| [Remove members from team](actions/remove-team-member.md) | delete | Removes members from a team in GrowthBook. |
| [Update a single team](actions/update-team.md) | update | Updates an existing team in GrowthBook. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get metric usage across experiments](actions/get-metric-usage.md) | read | Retrieves metric usage across GrowthBook experiments. |

### Visual Changeset

| Action | Operation | Description |
| --- | --- | --- |
| [Get a single visual changeset](actions/get-visual-changeset.md) | read | Retrieves a visual changeset from your GrowthBook organization. |
| [Get all visual changesets](actions/list-visual-changesets.md) | read | Retrieves visual changesets for a GrowthBook experiment. |
| [Create a visual change for a visual changeset](actions/post-visual-change.md) | create | Creates a visual change in a GrowthBook changeset. |
| [Create a visual changeset for an experiment](actions/post-visual-changesets.md) | create | Creates a visual changeset for a GrowthBook experiment. |
| [Update a visual change for a visual changeset](actions/put-visual-change.md) | update | Updates a visual change in a GrowthBook changeset. |
| [Update a visual changeset](actions/put-visual-changeset.md) | update | Updates a visual changeset in your GrowthBook organization. |

