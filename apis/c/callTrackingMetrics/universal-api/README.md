# <img src="https://images.mindcloud.co/apps/icons/call-tracking-metrics_1773750579693.png" alt="CallTrackingMetrics logo" width="28" height="28"> CallTrackingMetrics: Universal API

Track calls, manage routing, and analyze customer conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callTrackingMetrics/latest
- **Category:** Marketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://calltrackingmetrics.com
- **Vendor API docs:** https://www.postman.com/ctm-8695/calltrackingmetrics-s-public-workspace/documentation/0ygaqwq/ctm-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Active Account IDs And Names](actions/list-active-account-ids-and-names.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-active-account-ids-and-names/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves all available accounts from CallTrackingMetrics. |
| [List Active Account IDs And Names](actions/list-active-account-ids-and-names.md) | read | Retrieves active account IDs and names from CallTrackingMetrics. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves account activity records from CallTrackingMetrics. |

### Agency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agency Information](actions/get-agency-information.md) | read | Retrieves agency information details from CallTrackingMetrics. |

### Agent Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Events](actions/get-agent-events.md) | read | Retrieves agent event records from CallTrackingMetrics. |

### Call Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Setting Details](actions/get-call-setting-details.md) | read | Retrieves call setting details from CallTrackingMetrics. |
| [List Call Settings](actions/list-call-settings.md) | read | Retrieves call settings for an account from CallTrackingMetrics. |
| [Set Default Call Setting](actions/set-default-call-setting.md) | update | Sets a default call setting in CallTrackingMetrics. |
| [Update Call Setting](actions/update-call-setting.md) | update | Updates an existing call setting in CallTrackingMetrics. |

### Lookup Result

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Objects](actions/lookup-objects.md) | read | Retrieves lookup objects for an account from CallTrackingMetrics. |

### Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Setting Number Assignments](actions/list-call-setting-number-assignments.md) | read | Retrieves call setting number assignments from CallTrackingMetrics. |

### Tracking Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tracking Source](actions/create-tracking-source.md) | create | Creates a new tracking source in CallTrackingMetrics. |
| [Delete Tracking Source](actions/delete-tracking-source.md) | delete | Deletes an existing tracking source from CallTrackingMetrics. |
| [Get Tracking Source Details](actions/get-tracking-source-details.md) | read | Retrieves tracking source details from CallTrackingMetrics. |
| [List Tracking Sources](actions/list-tracking-sources.md) | read | Retrieves tracking sources for an account from CallTrackingMetrics. |
| [Update Tracking Source](actions/update-tracking-source.md) | update | Updates an existing tracking source in CallTrackingMetrics. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves detailed user information from CallTrackingMetrics. |
| [List Users](actions/list-users.md) | read | Retrieves users for an account from CallTrackingMetrics. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in CallTrackingMetrics. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from CallTrackingMetrics. |
| [Get Webhook Details](actions/get-webhook-details.md) | read | Retrieves detailed webhook information from CallTrackingMetrics. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks for an account from CallTrackingMetrics. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in CallTrackingMetrics. |

