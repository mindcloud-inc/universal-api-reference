# <img src="https://images.mindcloud.co/apps/icons/s-ignl4_1774559156685.png" alt="SIGNL4 logo" width="28" height="28"> SIGNL4: Universal API

SIGNL4 is a mobile alerting, incident response, and on-call duty management platform for routing alerts, events, schedules, teams, and user duty workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sIGNL4/latest
- **Category:** Support / Ticketing
- **Actions:** 47
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.signl4.com
- **Vendor API docs:** https://docs.signl4.com/integrations/rest-api/rest-api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (47)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Alert](actions/acknowledge-alert.md) | update | Updates an alert as acknowledged in SIGNL4. |
| [Close Alert](actions/close-alert.md) | update | Updates an alert as closed in SIGNL4. |
| [Get Alert](actions/get-alert.md) | read | Retrieves an alert from SIGNL4 by ID. |
| [Get Alert Details](actions/get-alert-details.md) | read | Retrieves alert details from SIGNL4. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves alerts from SIGNL4. |
| [Trigger Alert](actions/trigger-alert.md) | create | Creates an alert in SIGNL4. |

### Alert Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Annotate Alert](actions/annotate-alert.md) | create | Creates an annotation for an alert in SIGNL4. |

### Alert Distribution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Distribution](actions/get-alert-distribution.md) | read | Retrieves alert distribution details from SIGNL4. |

### Alert Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Notifications](actions/get-alert-notifications.md) | read | Retrieves alert notifications from SIGNL4. |

### Alert Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Parameters](actions/get-alert-parameters.md) | read | Retrieves alert parameters from SIGNL4. |

### Alert Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alert Summary](actions/create-alert-summary.md) | create | Creates an alert summary in SIGNL4. |
| [Get Alert Summary](actions/get-alert-summary.md) | read | Retrieves an alert summary from SIGNL4. |

### Alert Timeline Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Timeline](actions/get-alert-timeline.md) | read | Retrieves an alert timeline from SIGNL4. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a category in SIGNL4. |
| [Delete Category](actions/delete-category.md) | delete | Deletes a category from SIGNL4. |
| [List Team Categories](actions/list-team-categories.md) | read | Retrieves categories for a team from SIGNL4. |
| [Update Category](actions/update-category.md) | update | Updates a category in SIGNL4. |

### Category Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category Metrics](actions/get-category-metrics.md) | read | Retrieves category metrics from SIGNL4. |

### Duty

| Action | Operation | Description |
| --- | --- | --- |
| [Get Duty Summary](actions/get-duty-summary.md) | read | Retrieves duty summaries from SIGNL4. |
| [Punch User In](actions/punch-user-in.md) | update | Updates a user's duty status to on-duty in SIGNL4. |
| [Punch User Out](actions/punch-user-out.md) | update | Updates a user's duty status to off-duty in SIGNL4. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates an event in SIGNL4. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from SIGNL4 by ID. |
| [List Events](actions/list-events.md) | read | Retrieves events from SIGNL4. |

### Event Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Overview](actions/get-event-overview.md) | read | Retrieves an event overview from SIGNL4. |

### Event Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Parameters](actions/get-event-parameters.md) | read | Retrieves event parameters from SIGNL4. |

### Event Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Source](actions/create-event-source.md) | create | Creates an event source in SIGNL4. |
| [Delete Event Source](actions/delete-event-source.md) | delete | Deletes an event source from SIGNL4. |
| [Get Event Source](actions/get-event-source.md) | read | Retrieves an event source from SIGNL4 by ID. |
| [List Event Sources](actions/list-event-sources.md) | read | Retrieves event sources from SIGNL4. |
| [Update Event Source](actions/update-event-source.md) | update | Updates an event source in SIGNL4. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Event Sources](actions/list-team-event-sources.md) | read | Retrieves event sources for a team from SIGNL4. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Report](actions/get-alert-report.md) | read | Retrieves an alert report from SIGNL4. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from SIGNL4 by ID. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from SIGNL4. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from SIGNL4 by ID. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from SIGNL4. |

### Team Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Team](actions/add-user-to-team.md) | create | Creates a team membership in SIGNL4. |
| [List Team Memberships](actions/list-team-memberships.md) | read | Retrieves team memberships from SIGNL4. |
| [Remove Team Membership](actions/remove-team-membership.md) | delete | Deletes a team membership from SIGNL4. |
| [Update Team Membership](actions/update-team-membership.md) | update | Updates a team membership in SIGNL4. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Alert Settings](actions/get-team-alert-settings.md) | read | Retrieves alert settings for a team from SIGNL4. |
| [Get Team Setup Progress](actions/get-team-setup-progress.md) | read | Retrieves team setup progress from SIGNL4. |
| [List Subscription Teams](actions/list-subscription-teams.md) | read | Retrieves teams for a subscription from SIGNL4. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from SIGNL4 by ID. |
| [List Users](actions/list-users.md) | read | Retrieves users from SIGNL4. |

### User Duty Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Duty Status](actions/get-user-duty-status.md) | read | Retrieves a user's duty status from SIGNL4. |

