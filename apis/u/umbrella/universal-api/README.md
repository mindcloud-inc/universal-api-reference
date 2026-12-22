# <img src="https://images.mindcloud.co/apps/icons/images-34_1774903488733.png" alt="Umbrella logo" width="28" height="28"> Umbrella: Universal API

Cisco Umbrella provides cloud-delivered DNS-layer security and exposes APIs for managing users, roles, alert rules, alerts, integrations, and organization lookups through the Umbrella and Cisco SSE admin APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/umbrella/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cisco.com/site/us/en/products/security/umbrella/index.html
- **Vendor API docs:** https://developer.cisco.com/docs/cloud-security/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Roles](actions/list-roles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umbrella/actions/list-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Count Active Alerts](actions/count-active-alerts.md) | read | Retrieves the count of active alerts from Umbrella. |
| [List Active Alerts](actions/list-active-alerts.md) | read | Retrieves active alert records from Umbrella. |
| [List Active High Severity Alerts](actions/list-active-high-severity-alerts.md) | read | Retrieves active high-severity alerts from Umbrella. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves alert records from your Umbrella organization. |
| [List Alerts With Context](actions/list-alerts-with-context.md) | read | Retrieves alerts with context metadata from Umbrella. |
| [List Archived Alerts](actions/list-archived-alerts.md) | read | Retrieves archived alert records from Umbrella. |
| [List Dismissed Alerts](actions/list-dismissed-alerts.md) | read | Retrieves dismissed alert records from Umbrella. |
| [List High Severity Alerts](actions/list-high-severity-alerts.md) | read | Retrieves high-severity alert records from Umbrella. |
| [List Info Alerts](actions/list-info-alerts.md) | read | Retrieves informational alert records from Umbrella. |
| [List Low Severity Alerts](actions/list-low-severity-alerts.md) | read | Retrieves low-severity alert records from Umbrella. |
| [List Medium Severity Alerts](actions/list-medium-severity-alerts.md) | read | Retrieves medium-severity alert records from Umbrella. |
| [List Resolved Alerts](actions/list-resolved-alerts.md) | read | Retrieves resolved alert records from Umbrella. |

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alert Rule](actions/create-alert-rule.md) | create | Creates a new alert rule in Umbrella. |
| [Delete Alert Rules](actions/delete-alert-rules.md) | delete | Deletes existing alert rules from Umbrella. |
| [Get Alert Rule](actions/get-alert-rule.md) | read | Retrieves an alert rule from Umbrella. |
| [List Alert Rules](actions/list-alert-rules.md) | read | Retrieves alert rule definitions from Umbrella. |
| [Update Alert Rule](actions/update-alert-rule.md) | update | Updates an existing alert rule in Umbrella. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Integration](actions/create-webhook-integration.md) | create | Creates a new webhook integration in Umbrella. |
| [Delete Integration](actions/delete-integration.md) | delete | Deletes an existing integration from Umbrella. |
| [Get Integration](actions/get-integration.md) | read | Retrieves integration details from your Umbrella organization. |
| [List Active Integrations](actions/list-active-integrations.md) | read | Retrieves active integration records from Umbrella. |
| [List Chrome Enterprise Integrations](actions/list-chrome-enterprise-integrations.md) | read | Retrieves Chrome Enterprise integrations from Umbrella. |
| [List Created Integrations](actions/list-created-integrations.md) | read | Retrieves integrations in created status from Umbrella. |
| [List Inactive Integrations](actions/list-inactive-integrations.md) | read | Retrieves inactive integration records from Umbrella. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integration records from your Umbrella organization. |
| [List Intune Integrations](actions/list-intune-integrations.md) | read | Retrieves Intune integration records from Umbrella. |
| [List Jamf Integrations](actions/list-jamf-integrations.md) | read | Retrieves Jamf integration records from Umbrella. |
| [List Webhook Integrations](actions/list-webhook-integrations.md) | read | Retrieves webhook integration records from Umbrella. |
| [Update Integration](actions/update-integration.md) | update | Updates an existing integration in Umbrella. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations by Email](actions/list-organizations-by-email.md) | read | Finds provider organizations in Umbrella by member email. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves user role definitions from Umbrella. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Umbrella. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Umbrella. |
| [Get User](actions/get-user.md) | read | Retrieves user account details from Umbrella. |
| [List Users](actions/list-users.md) | read | Retrieves user accounts from your Umbrella organization. |

