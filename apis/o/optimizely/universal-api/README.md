# <img src="https://images.mindcloud.co/apps/icons/optimizely-icon_1775482531456.png" alt="Optimizely logo" width="28" height="28"> Optimizely: Universal API

Use Optimizely Web Experimentation v2 to manage projects, campaigns, experiments, pages, audiences, events, attributes, extensions, groups, sections, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/optimizely/latest
- **Category:** Marketing
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.optimizely.com/
- **Vendor API docs:** https://docs.developers.optimizely.com/web-experimentation/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (35)

### Audiences

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audience](actions/get-audience.md) | read | Retrieves audience details from the Optimizely API. |
| [List Audiences](actions/list-audiences.md) | read | Retrieves a list of audiences from Optimizely. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [List Changes](actions/list-changes.md) | read | Retrieves project change history from the Optimizely API. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves campaign details from the Optimizely API. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from Optimizely. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attribute](actions/get-attribute.md) | read | Retrieves attribute details from the Optimizely API. |
| [List Attributes](actions/list-attributes.md) | read | Retrieves a list of attributes from Optimizely. |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Environment](actions/get-environment.md) | read | Retrieves environment details from the Optimizely API. |
| [Get Environment Datafile](actions/get-environment-datafile.md) | read | Retrieves an environment datafile from Optimizely. |
| [List Environments](actions/list-environments.md) | read | Retrieves a list of environments from Optimizely. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves event details from the Optimizely API. |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from Optimizely. |

### Experiments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experiment](actions/get-experiment.md) | read | Retrieves experiment details from the Optimizely API. |
| [List Experiments](actions/list-experiments.md) | read | Retrieves a list of experiments from Optimizely. |

### Feature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feature](actions/get-feature.md) | read | Retrieves feature details from the Optimizely API. |
| [List Features](actions/list-features.md) | read | Retrieves a list of features from Optimizely. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves an exclusion group from Optimizely. |
| [List Groups](actions/list-groups.md) | read | Retrieves exclusion groups from the Optimizely API. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extension](actions/get-extension.md) | read | Retrieves extension details from the Optimizely API. |
| [List Extensions](actions/list-extensions.md) | read | Retrieves a list of extensions from Optimizely. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Section](actions/get-section.md) | read | Retrieves a section from an Optimizely experiment. |
| [List Sections](actions/list-sections.md) | read | Retrieves sections for an experiment in Optimizely. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves page details from the Optimizely API. |
| [List Pages](actions/list-pages.md) | read | Retrieves a list of pages from Optimizely. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves project details from the Optimizely API. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Optimizely. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Results](actions/get-campaign-results.md) | read | Retrieves results for a campaign in Optimizely. |
| [Get Experiment Results](actions/get-experiment-results.md) | read | Retrieves results for an experiment in Optimizely. |
| [Get Experiment Timeseries](actions/get-experiment-timeseries.md) | read | Retrieves experiment time series from Optimizely. |

### Service Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subject Access Request](actions/get-subject-access-request.md) | read | Retrieves a subject access request from Optimizely. |
| [List Subject Access Requests](actions/list-subject-access-requests.md) | read | Retrieves subject access requests from Optimizely. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read | Retrieves plan and usage information from Optimizely. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Search Entities](actions/search-entities.md) | read | Finds entities in Optimizely by search query. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves webhook details from the Optimizely API. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks for a project in Optimizely. |

