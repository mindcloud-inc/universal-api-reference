# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-18-at-15_1773857355493.png" alt="Vybit logo" width="28" height="28"> Vybit: Universal API

Vybit lets you create, trigger, subscribe to, and manage custom sound notifications and reminders.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vybit/latest
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vybit.net
- **Vendor API docs:** https://developer.vybit.net/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Legacy Trigger Response

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Vybit Notification (Legacy OAuth)](actions/trigger-vybit-notification-legacy-oauth.md) | create |  |

### Legacy Vybit

| Action | Operation | Description |
| --- | --- | --- |
| [List Vybits (Legacy OAuth)](actions/list-vybits-legacy-oauth.md) | read |  |

### Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Log Entry](actions/get-log-entry.md) | read |  |
| [List All Logs](actions/list-all-logs.md) | read |  |
| [List Logs for Owned Vybit](actions/list-logs-for-owned-vybit.md) | read |  |
| [List Logs for Subscription Following](actions/list-logs-for-subscription-following.md) | read |  |

### Oauth Token Status

| Action | Operation | Description |
| --- | --- | --- |
| [Validate OAuth Token](actions/validate-oauth-token.md) | read |  |

### Peep

| Action | Operation | Description |
| --- | --- | --- |
| [Get Peep](actions/get-peep.md) | read |  |
| [Invite User to Vybit](actions/invite-user-to-vybit.md) | create |  |
| [List All Peeps](actions/list-all-peeps.md) | read |  |
| [List Peeps for Vybit](actions/list-peeps-for-vybit.md) | read |  |
| [Remove Peep](actions/remove-peep.md) | delete |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read |  |

### Public Vybit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Public Vybit by Subscription Key](actions/get-public-vybit-by-subscription-key.md) | read |  |
| [List Public Vybits](actions/list-public-vybits.md) | read |  |

### Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reminder](actions/create-reminder.md) | create |  |
| [Delete Reminder](actions/delete-reminder.md) | delete |  |
| [List Reminders](actions/list-reminders.md) | read |  |
| [Update Reminder](actions/update-reminder.md) | update |  |

### Sound

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sound Details](actions/get-sound-details.md) | read |  |
| [Search Sounds](actions/search-sounds.md) | read |  |

### Sound Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Play Sound](actions/play-sound.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Status](actions/get-api-status.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Following](actions/get-subscription-following.md) | read |  |
| [List Vybit Subscriptions](actions/list-vybit-subscriptions.md) | read |  |
| [Send Notification to Group](actions/send-notification-to-group.md) | create |  |
| [Send Notification to Owner](actions/send-notification-to-owner.md) | create |  |
| [Subscribe to Vybit](actions/subscribe-to-vybit.md) | create |  |
| [Unsubscribe from Vybit](actions/unsubscribe-from-vybit.md) | delete |  |
| [Update Subscription Following](actions/update-subscription-following.md) | update |  |

### Usage Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage Metrics](actions/get-usage-metrics.md) | read |  |

### Vybit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vybit](actions/create-vybit.md) | create |  |
| [Delete Vybit](actions/delete-vybit.md) | delete |  |
| [Get Vybit](actions/get-vybit.md) | read |  |
| [List Vybits](actions/list-vybits.md) | read |  |
| [Trigger Vybit Notification](actions/trigger-vybit-notification.md) | create |  |
| [Update Vybit](actions/update-vybit.md) | update |  |

