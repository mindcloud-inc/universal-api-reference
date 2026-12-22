# <img src="https://images.mindcloud.co/apps/icons/pinghome_1774900558922.png" alt="Pinghome logo" width="28" height="28"> Pinghome: Universal API

Pinghome is an uptime monitoring and incident management platform for websites, APIs, servers, status pages, and on-call operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pinghome/latest
- **Category:** IT Operations / Observability
- **Actions:** 72
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pinghome.io
- **Vendor API docs:** https://docs.pinghome.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Customer Profile](actions/get-customer-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/get-customer-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (72)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Personal Notification Channel](actions/delete-personal-notification-channel.md) | delete | Deletes an existing personal notification channel from Pinghome. |
| [List Personal Notification Channels](actions/list-personal-notification-channels.md) | read | Retrieves personal notification channels from Pinghome. |
| [List Team Notification Channels](actions/list-team-notification-channels.md) | read | Retrieves team notification channels from Pinghome. |
| [Update Personal Notification Channel](actions/update-personal-notification-channel.md) | update | Updates an existing personal notification channel in Pinghome. |
| [Update Personal Notification Channel Status](actions/update-personal-notification-channel-status.md) | update | Updates personal notification channel status in Pinghome. |
| [Update Team Notification Channel](actions/update-team-notification-channel.md) | update | Updates an existing team notification channel in Pinghome. |
| [Update Team Notification Channel Status](actions/update-team-notification-channel-status.md) | update | Updates team notification channel status in Pinghome. |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuspage Components](actions/list-statuspage-components.md) | read | Retrieves statuspage components from Pinghome. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Profile](actions/get-customer-profile.md) | read | Retrieves customer profile information from Pinghome. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Update Customer Information](actions/update-customer-information.md) | update | Updates existing customer information in Pinghome. |

### Domain Cname Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Cname Settings](actions/get-domain-cname-settings.md) | read | Retrieves domain CNAME settings from Pinghome. |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in Pinghome. |
| [List Team Incidents](actions/list-team-incidents.md) | read | Retrieves team incidents from Pinghome. |
| [Update Incident](actions/update-incident.md) | update | Updates an existing incident in Pinghome. |

### Incident Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Incident Actions](actions/list-incident-actions.md) | read | Retrieves incident actions from Pinghome. |

### Organisation Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Update Organisation Plan](actions/update-organisation-plan.md) | update | Updates the organisation plan in Pinghome. |

### Organisation Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organisation Usage](actions/get-organisation-usage.md) | read | Retrieves organisation usage from Pinghome. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Payment Method Information](actions/get-account-payment-method-information.md) | read | Retrieves account payment method information from Pinghome. |

### Personal Notification Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Personal Notification Channel](actions/create-personal-notification-channel.md) | create | Creates a new personal notification channel in Pinghome. |

### Plan Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan Limits By Version](actions/get-plan-limits-by-version.md) | read | Retrieves plan limits from Pinghome by version. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [View Heartbeat Statistics](actions/view-heartbeat-statistics.md) | read | Retrieves heartbeat statistics from Pinghome. |
| [View Uptime Monitor Performance Report](actions/view-uptime-monitor-performance-report.md) | read | Retrieves an uptime monitor performance report from Pinghome. |
| [View Uptime Monitor Response Log History](actions/view-uptime-monitor-response-log-history.md) | read | Retrieves uptime monitor response log history from Pinghome. |
| [View Uptime Monitor State Change History](actions/view-uptime-monitor-state-change-history.md) | read | Retrieves uptime monitor state change history from Pinghome. |

### Ruleset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ruleset](actions/create-ruleset.md) | create | Creates a new ruleset in Pinghome. |
| [Delete Ruleset](actions/delete-ruleset.md) | delete | Deletes an existing ruleset from Pinghome. |
| [List Rulesets](actions/list-rulesets.md) | read | Retrieves rulesets from Pinghome. |
| [Update Ruleset](actions/update-ruleset.md) | update | Updates an existing ruleset in Pinghome. |

### Ruleset Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Ruleset Actions](actions/list-ruleset-actions.md) | read | Retrieves ruleset actions from Pinghome. |
| [Update Ruleset Actions](actions/update-ruleset-actions.md) | update | Updates existing ruleset actions in Pinghome. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Oncall Schedule](actions/create-oncall-schedule.md) | create | Creates a new on-call schedule in Pinghome. |
| [Delete Oncall Schedule](actions/delete-oncall-schedule.md) | delete | Deletes an existing on-call schedule from Pinghome. |
| [List Customer Schedules](actions/list-customer-schedules.md) | read | Retrieves customer schedules from Pinghome. |
| [Update Oncall Schedule](actions/update-oncall-schedule.md) | update | Updates an existing on-call schedule in Pinghome. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a new service in Pinghome. |
| [Get Service Details](actions/get-service-details.md) | read | Retrieves service details from Pinghome. |

### Service Health

| Action | Operation | Description |
| --- | --- | --- |
| [Check Service Health Status](actions/check-service-health-status.md) | read | Retrieves service health status from Pinghome. |

### Statuspage

| Action | Operation | Description |
| --- | --- | --- |
| [Create Statuspage](actions/create-statuspage.md) | create | Creates a new statuspage in Pinghome. |
| [Delete Statuspage](actions/delete-statuspage.md) | delete | Deletes an existing statuspage from Pinghome. |
| [Get Comprehensive Statuspage Details](actions/get-comprehensive-statuspage-details.md) | read | Retrieves comprehensive statuspage details from Pinghome. |
| [Get Statuspage](actions/get-statuspage.md) | read | Retrieves a statuspage from Pinghome. |
| [List Statuspages For Organisation](actions/list-statuspages-for-organisation.md) | read | Retrieves organisation statuspages from Pinghome. |
| [Update Statuspage](actions/update-statuspage.md) | update | Updates an existing statuspage in Pinghome. |
| [Update Statuspage Status](actions/update-statuspage-status.md) | update | Updates statuspage status in Pinghome. |

### Statuspage Component Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statistics For Statuspage Component](actions/get-statistics-for-statuspage-component.md) | read | Retrieves statuspage component statistics from Pinghome. |

### Statuspage Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription For Statuspages](actions/create-subscription-for-statuspages.md) | create | Creates a new statuspage subscription in Pinghome. |
| [Delete Statuspage Subscription](actions/delete-statuspage-subscription.md) | delete | Deletes an existing statuspage subscription from Pinghome. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes an existing subscription from Pinghome. |
| [List Statuspage Subscriptions](actions/list-statuspage-subscriptions.md) | read | Retrieves statuspage subscriptions from Pinghome. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Pinghome. |

### Subscription Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Payment History](actions/get-subscription-payment-history.md) | read | Retrieves subscription payment history from Pinghome. |

### Subscription Proration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Proration Details](actions/get-subscription-proration-details.md) | read | Retrieves subscription proration details from Pinghome. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in Pinghome. |

### Team Notification Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team Notification Channel](actions/create-team-notification-channel.md) | create | Creates a new team notification channel in Pinghome. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Team](actions/delete-team.md) | delete | Deletes an existing team from Pinghome. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Pinghome. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Change Uptime Monitor Status](actions/change-uptime-monitor-status.md) | update | Updates uptime monitor status in Pinghome. |
| [Delete Single Heartbeat Monitor](actions/delete-single-heartbeat-monitor.md) | delete | Deletes an existing heartbeat monitor from Pinghome. |
| [Delete Uptime Monitor](actions/delete-uptime-monitor.md) | delete | Deletes an existing uptime monitor from Pinghome. |
| [Get Specific Heartbeat Information](actions/get-specific-heartbeat-information.md) | read | Retrieves specific heartbeat information from Pinghome. |
| [Get Specific Uptime Monitor](actions/get-specific-uptime-monitor.md) | read | Retrieves a specific uptime monitor from Pinghome. |
| [List Service Heartbeats](actions/list-service-heartbeats.md) | read | Retrieves service heartbeats from Pinghome. |
| [List Uptime Monitor Regions](actions/list-uptime-monitor-regions.md) | read | Retrieves uptime monitor regions from Pinghome. |
| [Setup Heartbeat Monitor](actions/setup-heartbeat-monitor.md) | create | Creates a new heartbeat monitor in Pinghome. |
| [Update Heartbeat Monitor](actions/update-heartbeat-monitor.md) | update | Updates an existing heartbeat monitor in Pinghome. |
| [Update Uptime Monitor](actions/update-uptime-monitor.md) | update | Updates an existing uptime monitor in Pinghome. |

### Uptime Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Uptime Monitor](actions/create-uptime-monitor.md) | create | Creates a new uptime monitor in Pinghome. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Pinghome. |
| [Update Team Member](actions/update-team-member.md) | update | Updates an existing team member in Pinghome. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Pinghome. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Pinghome. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read | Retrieves webhook events from Pinghome. |

