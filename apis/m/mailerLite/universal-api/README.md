# <img src="https://images.mindcloud.co/apps/icons/id-d35ig-ke-logos_1772746187515.png" alt="MailerLite logo" width="28" height="28"> MailerLite: Universal API

Manage subscribers, send campaigns, automate emails, and grow audiences.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailerLite/latest
- **Category:** Marketing
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailerlite.com
- **Vendor API docs:** https://developers.mailerlite.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Subscribers](actions/list-subscribers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Automation](actions/create-draft-automation.md) | create | Creates a draft automation in MailerLite. |
| [Get Automation](actions/get-automation.md) | read | Retrieves a single automation from MailerLite. |
| [List Automations](actions/list-automations.md) | read | Retrieves a page of automations from MailerLite. |

### Automation Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation Subscriber Activity](actions/get-automation-subscriber-activity.md) | read | Retrieves subscriber activity for an automation in MailerLite. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Ready Campaign](actions/cancel-ready-campaign.md) | update | Cancels a ready campaign in MailerLite. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in MailerLite. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a single campaign from MailerLite. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from MailerLite by status or type. |
| [Schedule Campaign](actions/schedule-campaign.md) | update | Schedules a campaign in MailerLite, or sends it immediately. |
| [Update Campaign](actions/update-campaign.md) | update | Updates a draft campaign in MailerLite. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a subscriber field in MailerLite. |
| [List Fields](actions/list-fields.md) | read | Retrieves all subscriber fields from MailerLite. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Subscriber to Group](actions/assign-subscriber-to-group.md) | update | Assigns an existing subscriber to a group in MailerLite. |
| [Create Group](actions/create-group.md) | create | Creates a new group in MailerLite. |
| [Import Bulk Subscribers to Group](actions/import-bulk-subscribers-to-group.md) | update | Imports multiple subscribers into a group in MailerLite. |
| [List Group Subscribers](actions/list-group-subscribers.md) | read | Retrieves subscribers from a specific group in MailerLite. |
| [List Groups](actions/list-groups.md) | read | Retrieves a page of groups from MailerLite. |
| [Unassign Subscriber from Group](actions/unassign-subscriber-from-group.md) | delete | Removes a subscriber from a group in MailerLite. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in MailerLite. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves a page of segments from MailerLite. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Upsert Subscriber](actions/create-or-upsert-subscriber.md) | create | Creates a subscriber in MailerLite, or updates one with the same email. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes a subscriber from MailerLite while keeping their information. |
| [Forget Subscriber](actions/forget-subscriber.md) | delete | Deletes a subscriber from MailerLite and permanently removes their data. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from MailerLite by ID or email. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves a page of subscribers from MailerLite. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in MailerLite. |

### Subscriber Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber Activity](actions/get-subscriber-activity.md) | read | Retrieves activity for a subscriber in MailerLite. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in MailerLite. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhook endpoints from MailerLite. |

