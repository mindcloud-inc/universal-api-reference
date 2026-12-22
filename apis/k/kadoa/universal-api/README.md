# <img src="https://images.mindcloud.co/apps/icons/id9pdpn-muy-logos_1772045715796.jpeg" alt="Kadoa logo" width="28" height="28"> Kadoa: Universal API

Extract web data, run workflows, monitor sites, and manage schemas.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kadoa/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 44
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kadoa.com
- **Vendor API docs:** https://docs.kadoa.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Schemas](actions/list-schemas.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/list-schemas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (44)

### Changes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Change](actions/get-change.md) | read |  |
| [List Changes](actions/list-changes.md) | read |  |

### Crawl Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crawl Page Content](actions/get-crawl-page-content.md) | read |  |
| [Get Crawl Pages](actions/get-crawl-pages.md) | read |  |
| [Get Crawl Status](actions/get-crawl-status.md) | read |  |
| [Start Crawl](actions/start-crawl.md) | create |  |

### Event Types

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Type](actions/get-event-type.md) | read |  |
| [List Event Types](actions/list-event-types.md) | read |  |

### Extractions

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data](actions/extract-data.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Notification Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notification Channel](actions/create-notification-channel.md) | create |  |
| [Delete Notification Channel](actions/delete-notification-channel.md) | delete |  |
| [Get Notification Channel](actions/get-notification-channel.md) | read |  |
| [List Notification Channels](actions/list-notification-channels.md) | read |  |
| [Update Notification Channel](actions/update-notification-channel.md) | update |  |

### Notification Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notification Settings](actions/create-notification-settings.md) | create |  |
| [Delete Notification Settings](actions/delete-notification-settings.md) | delete |  |
| [Get Notification Settings](actions/get-notification-settings.md) | read |  |
| [List Notification Settings](actions/list-notification-settings.md) | read |  |
| [Update Notification Settings](actions/update-notification-settings.md) | update |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Test Notification](actions/test-notification.md) | create |  |

### Schemas

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schema](actions/create-schema.md) | create |  |
| [Delete Schema](actions/delete-schema.md) | delete |  |
| [Get Schema](actions/get-schema.md) | read |  |
| [List Schemas](actions/list-schemas.md) | read |  |
| [Update Schema](actions/update-schema.md) | update |  |

### Validation Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Config](actions/get-validation-config.md) | read |  |
| [Toggle Validation](actions/toggle-validation.md) | update |  |

### Validation Results

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Results](actions/get-validation-results.md) | read |  |

### Validation Rules

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Approve Rules](actions/bulk-approve-rules.md) | update |  |
| [Bulk Delete Rules](actions/bulk-delete-rules.md) | delete |  |
| [Generate Validation Rules](actions/generate-validation-rules.md) | create |  |
| [List Validation Rules](actions/list-validation-rules.md) | read |  |

### Workflow Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Data](actions/get-workflow-data.md) | read |  |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow History](actions/get-workflow-history.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create |  |
| [Delete Workflow](actions/delete-workflow.md) | delete |  |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |
| [Pause Workflow](actions/pause-workflow.md) | update |  |
| [Resume Workflow](actions/resume-workflow.md) | update |  |
| [Run Workflow](actions/run-workflow.md) | update |  |
| [Schedule Workflow](actions/schedule-workflow.md) | update |  |
| [Update Workflow Metadata](actions/update-workflow-metadata.md) | update |  |

