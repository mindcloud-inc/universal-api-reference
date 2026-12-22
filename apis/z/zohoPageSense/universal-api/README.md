# <img src="https://images.mindcloud.co/apps/icons/zoho-page-sense_1774035102349.png" alt="Zoho PageSense logo" width="28" height="28"> Zoho PageSense: Universal API

Track goals, analyze behavior, and run website experiments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoPageSense/latest
- **Category:** Marketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pagesense.zoho.com
- **Vendor API docs:** https://www.zoho.com/pagesense/developerguide/apidocs/absplittestoverview.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project Goals](actions/get-project-goals.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/get-project-goals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalName": "Ava Chen",
    "projectLinkname": "https://example.com"
  }
}'
```

## Actions (19)

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [List Predefined & Custom Audiences](actions/list-predefined-custom-audiences.md) | read | Retrieves predefined and custom audiences from Zoho PageSense. |
| [List Selected Audiences](actions/list-selected-audiences.md) | read | Retrieves selected audiences from Zoho PageSense. |
| [Update Experiment Audience](actions/update-experiment-audience.md) | update | Updates experiment audience settings in Zoho PageSense. |

### Custom Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Event](actions/create-custom-event.md) | create | Creates a custom event in Zoho PageSense. |
| [List Custom Events](actions/list-custom-events.md) | read | Retrieves custom events from Zoho PageSense. |

### Experiment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Experiment](actions/create-experiment.md) | create | Creates an experiment in Zoho PageSense. |
| [Get Experiment Details](actions/get-experiment-details.md) | read | Retrieves experiment details from Zoho PageSense. |
| [Publish Experiment](actions/publish-experiment.md) | update | Publishes an experiment in Zoho PageSense. |
| [Update Experiment Variations](actions/update-experiment-variations.md) | update | Updates experiment variations in Zoho PageSense. |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Goal for Experiment](actions/create-goal-for-experiment.md) | create | Creates an experiment goal in Zoho PageSense. |
| [Create Project Goal](actions/create-project-goal.md) | create | Creates a project goal in Zoho PageSense. |
| [Delete Goal for Experiment](actions/delete-goal-for-experiment.md) | delete | Deletes an experiment goal from Zoho PageSense. |
| [Delete Project Goal](actions/delete-project-goal.md) | delete | Deletes a project goal from Zoho PageSense. |
| [Get Project Goals](actions/get-project-goals.md) | read | Retrieves project goals from Zoho PageSense. |
| [Update Goal for Experiment](actions/update-goal-for-experiment.md) | update | Updates an experiment goal in Zoho PageSense. |
| [Update Project Goal](actions/update-project-goal.md) | update | Updates an existing project goal in Zoho PageSense. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Day-Wise Stats Reports](actions/day-wise-stats-reports.md) | read | Retrieves day-wise stats reports from Zoho PageSense. |
| [Individual Stats Report](actions/individual-stats-report.md) | read | Retrieves an individual stats report from Zoho PageSense. |
| [Total Stats Report](actions/total-stats-report.md) | read | Retrieves a total stats report from Zoho PageSense. |

